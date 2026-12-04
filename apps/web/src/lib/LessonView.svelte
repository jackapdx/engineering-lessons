<script lang="ts">
  import { getLesson, revealAnswer, getNextLessonSlug, listLessons } from './lessons-api';
  import { highlightCodeBlocks } from './syntax-highlight';
  import { isCompleted, markCompleted } from './progress-store';
  import { vocabTooltip } from './vocab-tooltip-action';
  import type { Lesson, LessonMeta, AttemptOption } from './types';
  let { slug, navigate, sectionHash = '' }: { slug: string; navigate: (to: string) => void; sectionHash?: string } = $props();

  let lesson = $state<Lesson | null>(null);
  let loading = $state(true);
  let error = $state<string | null>(null);
  let completed = $state(false);

  // Completion state
  let showCompletion = $state(false);
  let nextLessonMeta = $state<LessonMeta | null>(null);
  
  // Learning loop state
  let currentStep = $state(0);
  let selectedOption = $state<number | null>(null);
  let showFeedback = $state(false);
  let checkpointRevealed = $state(false);
  let checkpointAnswer = $state<string | null>(null);
  let checkpointNote = $state('');

  const totalSteps = $derived(lesson ? lesson.sections.length : 0);
  const currentSection = $derived(lesson?.sections[currentStep] ?? null);

  // Merged sections for progress bar: only merge reflect + trailing related sections
  const mergedSections = $derived.by(() => {
    if (!lesson) return [];
    const result: { idx: number; types: string[] }[] = [];
    let i = 0;
    while (i < lesson.sections.length) {
      const s = lesson.sections[i];
      if (s.type === 'reflect') {
        // Collect reflect + any trailing non-interactive sections (related, etc.)
        const types: string[] = [s.type];
        i++;
        const interactive = new Set(['attempt', 'checkpoint']);
        while (i < lesson.sections.length && !interactive.has(lesson.sections[i].type)) {
          types.push(lesson.sections[i].type);
          i++;
        }
        result.push({ idx: i - types.length, types });
      } else {
        result.push({ idx: i, types: [s.type] });
        i++;
      }
    }
    return result;
  });

  const mergedTotalSteps = $derived(mergedSections.length);
  const mergedCurrentIdx = $derived.by(() => {
    // Find which merged group contains currentStep
    for (let g = 0; g < mergedSections.length; g++) {
      const group = mergedSections[g];
      const start = group.idx;
      const end = start + group.types.length;
      if (currentStep >= start && currentStep < end) return g;
    }
    return mergedSections.length - 1;
  });

  // Merge reflect + trailing related sections into one view
  const trailingSections = $derived.by(() => {
    if (!lesson || !currentSection) return [];
    // Only merge when current section is reflect
    if (currentSection.type !== 'reflect') return [];
    const interactive = new Set(['attempt', 'checkpoint']);
    const extras: typeof lesson.sections = [];
    for (let i = currentStep + 1; i < lesson.sections.length; i++) {
      const s = lesson.sections[i];
      if (interactive.has(s.type)) break;
      extras.push(s);
    }
    return extras;
  });

  const isLastStep = $derived(currentStep + trailingSections.length >= totalSteps - 1);

  let lastLoadedSlug = $state<string | null>(null);

  $effect(() => {
    // Only reload if slug actually changed
    if (slug !== lastLoadedSlug) {
      loadLesson();
    }
  });

  // Jump to section specified by URL hash (on load + browser back/forward)
  let lastSectionHash = $state('');
  $effect(() => {
    if (lesson && sectionHash && sectionHash !== lastSectionHash) {
      lastSectionHash = sectionHash;
      jumpToSection(sectionHash);
    }
  });

  // Sync URL hash with current section
  $effect(() => {
    if (lesson && currentSection) {
      const hash = `lesson/${slug}#${currentSection.type}`;
      if (window.location.hash.slice(1) !== hash) {
        window.history.replaceState(null, '', `#${hash}`);
      }
    }
  });

  function loadLesson() {
    loading = true;
    error = null;
    currentStep = 0;
    selectedOption = null;
    showFeedback = false;
    checkpointRevealed = false;
    checkpointAnswer = null;
    checkpointNote = '';
    showCompletion = false;
    nextLessonMeta = null;
    lastLoadedSlug = slug;

    try {
      const data = getLesson(slug);
      if (!data) throw new Error(`Lesson not found: ${slug}`);
      lesson = data;
      completed = isCompleted(slug);
      // Auto-reveal checkpoint answer if lesson is completed
      if (completed) {
        const cpIdx = data.sections?.findIndex(s => s.type === 'checkpoint');
        if (cpIdx != null && cpIdx >= 0) {
          const ans = revealAnswer(slug, cpIdx);
          checkpointAnswer = ans ?? null;
          checkpointRevealed = true;
        }
      }
    } catch (e: any) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  function selectOption(index: number) {
    selectedOption = index;
    showFeedback = true;
  }

  function nextStep() {
    selectedOption = null;
    showFeedback = false;
    checkpointRevealed = false;
    checkpointAnswer = null;
    checkpointNote = '';
    
    // Skip over trailing sections that were merged into current view
    const skip = trailingSections.length;
    if (currentStep + skip + 1 < totalSteps) {
      currentStep += skip + 1;
    }
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function prevStep() {
    selectedOption = null;
    showFeedback = false;
    checkpointRevealed = false;
    checkpointAnswer = null;
    checkpointNote = '';
    
    if (currentStep > 0) {
      currentStep--;
      // If we landed on a section that would have been merged by a previous reflect, 
      // go back one more to land on the reflect that merges them together
      if (currentStep > 0 && currentSection?.type !== 'reflect' && currentSection?.type !== 'attempt' && currentSection?.type !== 'checkpoint') {
        const prevType = lesson?.sections[currentStep - 1]?.type;
        if (prevType === 'reflect') {
          currentStep--;
        }
      }
    }
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  /** Jump to a merged step index (from progress bar tap) */
  function goToMergedStep(mergedIdx: number) {
    if (!lesson || mergedIdx >= mergedSections.length) return;
    const group = mergedSections[mergedIdx];
    if (!group) return;
    
    selectedOption = null;
    showFeedback = false;
    checkpointRevealed = false;
    checkpointAnswer = null;
    checkpointNote = '';
    currentStep = group.idx;
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  /** Jump to a section by type name (orient, attempt, feedback, explain, extend, checkpoint, reflect) */
  function jumpToSection(typeName: string) {
    if (!lesson) return;
    const idx = lesson.sections.findIndex(s => s.type === typeName);
    if (idx < 0) return;
    // Find which merged group contains this section index
    for (let g = 0; g < mergedSections.length; g++) {
      const group = mergedSections[g];
      const start = group.idx;
      const end = start + group.types.length;
      if (idx >= start && idx < end) {
        goToMergedStep(g);
        return;
      }
    }
  }

  function revealCheckpoint() {
    if (!checkpointRevealed) {
      const cpIdx = lesson?.sections.findIndex(s => s.type === 'checkpoint');
      if (cpIdx == null || cpIdx < 0) {
        checkpointAnswer = '<p>(ไม่พบเฉลยสำหรับบทเรียนนี้)</p>';
        checkpointRevealed = true;
        return;
      }
      const answer = revealAnswer(slug, cpIdx);
      checkpointAnswer = answer ?? '<p>(ไม่พบเฉลยสำหรับบทเรียนนี้)</p>';
      checkpointRevealed = true;
    }
  }

  function completeLesson() {
    if (showCompletion) return; // guard against double-click
    markCompleted(slug);
    completed = true;

    // Find next lesson in sequence
    const nextSlug = getNextLessonSlug(slug);
    if (nextSlug) {
      const allLessons = listLessons().sections.flatMap((s) => s.lessons);
      nextLessonMeta = allLessons.find((l) => l.slug === nextSlug) ?? null;
    } else {
      nextLessonMeta = null;
    }
    showCompletion = true;

    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function goNextLesson() {
    const next = nextLessonMeta;
    if (next) {
      showCompletion = false;
      nextLessonMeta = null;
      navigate(`lesson/${next.slug}`);
    }
  }


  function highlightOnUpdate(node: HTMLElement, _step?: number) {
    // Run after DOM settles
    requestAnimationFrame(() => {
      requestAnimationFrame(() => highlightCodeBlocks(node));
    });
    return {
      update(_newStep?: number) {
        requestAnimationFrame(() => {
          requestAnimationFrame(() => highlightCodeBlocks(node));
        });
      },
    };
  }

  const stageLabels: Record<string, string> = {
    orient: 'ปฐมนิเทศ',
    attempt: 'ลองทำ',
    feedback: 'ผลตอบรับ',
    explain: 'คำอธิบาย',
    extend: 'ขยายความ',
    checkpoint: 'จุดตรวจสอบ',
    reflect: 'สะท้อนคิด',
  };
  const stageLabel = (type: string | undefined) => (type && stageLabels[type]) || 'สะท้อนคิด';

  function optionState(option: AttemptOption, index: number): string {
    if (!showFeedback || selectedOption === null) return '';
    if (option.level === 'correct') return 'is-correct';
    if (index === selectedOption) return option.level === 'partial' ? 'is-partial' : 'is-incorrect';
    return 'is-dim';
  }

</script>

<div class="wrap ls">
  {#if loading}
    <div class="loading"><div class="spin" role="status" aria-label="กำลังโหลด"></div></div>
  {:else if error}
    <div class="alert" role="alert">เกิดข้อผิดพลาด: {error}</div>
    <button class="btn btn--line btn--sm" style="margin-top: 16px" onclick={() => navigate('overview')}>กลับหน้าบทเรียน</button>
  {:else if lesson}
    <button class="back" onclick={() => navigate('overview')}>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 6l-6 6 6 6" /></svg>
      บทเรียนทั้งหมด
    </button>

    <header class="ls__head">
      <div class="ls__meta">
        <span class="chip chip--accent">บทที่ {lesson.meta.number}</span>
        {#if lesson.meta.duration}<span class="dur">{lesson.meta.duration}</span>{/if}
        {#if completed}<span class="chip chip--ok">เรียนแล้ว</span>{/if}
      </div>
      <h1 class="ls__title">{lesson.meta.title}</h1>
    </header>

    <div class="ls__grid">
      <aside class="rail" aria-label="ขั้นตอนของบทเรียน">
        <p class="rail__label">ขั้นตอน</p>
        <ol class="steps">
          {#each mergedSections as group, gi}
            <li>
              <button
                class="step"
                class:is-done={gi < mergedCurrentIdx}
                class:is-current={gi === mergedCurrentIdx}
                aria-current={gi === mergedCurrentIdx ? 'step' : undefined}
                onclick={() => goToMergedStep(gi)}
              >
                <i>{gi + 1}</i>{stageLabel(group.types[0])}
              </button>
            </li>
          {/each}
        </ol>

        <div class="rail__bar">
          <div class="segs">
            {#each mergedSections as _group, gi}
              <button
                class="seg"
                class:is-done={gi < mergedCurrentIdx}
                class:is-current={gi === mergedCurrentIdx}
                aria-label="ไปขั้นตอนที่ {gi + 1}"
                onclick={() => goToMergedStep(gi)}
              ></button>
            {/each}
          </div>
          <p class="rail__now">ขั้นตอนที่ {mergedCurrentIdx + 1} จาก {mergedTotalSteps} · <b>{stageLabel(currentSection?.type)}</b></p>
        </div>
      </aside>

      <div>
        <article class="panel" use:highlightOnUpdate={currentStep} use:vocabTooltip>
          <h2 class="panel__title">{@html currentSection?.title || ''}</h2>

          {#if currentSection}
            {#if currentSection.type === 'attempt'}
              <div class="prose">{@html currentSection.content || ''}</div>

              <div class="note">
                <p class="note__q">{@html currentSection.attemptQuestion || ''}</p>
                <div class="opts">
                  {#each currentSection.attemptOptions as option, i}
                    <button class="opt {optionState(option, i)}" onclick={() => selectOption(i)} disabled={showFeedback}>
                      <i>{String.fromCharCode(65 + i)}</i>
                      <span>{option.text}</span>
                    </button>
                  {/each}
                </div>
              </div>

              {#if showFeedback && selectedOption !== null}
                {@const opt = (currentSection.attemptOptions ?? [])[selectedOption]}
                {#if opt}
                  <div class="verdict verdict--{opt.level}" role="status">
                    <div class="prose">{@html opt.analysis}</div>
                  </div>
                {/if}
              {/if}

            {:else if currentSection.type === 'checkpoint'}
              <div class="cp">
                <p class="cp__label">Quick check</p>
                <div class="prose">{@html currentSection.checkpointQuestion || ''}</div>

                <label class="sr-only" for="cp-note">คำตอบของคุณ</label>
                <textarea
                  id="cp-note"
                  bind:value={checkpointNote}
                  placeholder="เขียนคำตอบหรือโน้ตตรงนี้ (ไม่ถูกบันทึกถาวร)"
                  rows="4"
                  disabled={checkpointRevealed}
                  oninput={(e) => { const t = e.currentTarget as HTMLTextAreaElement; t.style.height = 'auto'; t.style.height = t.scrollHeight + 'px'; }}
                ></textarea>

                <div class="cp__row">
                  {#if !checkpointRevealed}
                    <span class="cp__hint">ลองเขียนคำตอบของคุณก่อน</span>
                    <button class="btn btn--solid btn--sm" onclick={revealCheckpoint}>ดูเฉลย</button>
                  {:else}
                    <span class="cp__hint">เทียบคำตอบของคุณกับเฉลยด้านล่าง</span>
                  {/if}
                </div>

                {#if checkpointRevealed}
                  <div class="cp__answer">
                    <p class="cp__answer-label">เฉลย</p>
                    <div class="prose">{@html checkpointAnswer || ''}</div>

                    {#if checkpointNote.trim()}
                      <div class="cp__mine">
                        <p class="cp__answer-label" style="color: var(--muted)">คำตอบของคุณ</p>
                        <p>{checkpointNote}</p>
                      </div>
                    {/if}
                  </div>
                {/if}
              </div>

            {:else}
              <div class="prose">
                {@html currentSection.content || ''}

                {#each trailingSections as ts}
                  <hr />
                  <h3>{@html ts.title || ''}</h3>
                  {@html ts.content || ''}
                {/each}
              </div>
            {/if}
          {/if}
        </article>

        <div class="pager">
          <button class="btn btn--line" onclick={prevStep} disabled={currentStep === 0}>ย้อนกลับ</button>
          {#if !isLastStep}
            <button class="btn btn--solid" onclick={nextStep}>ถัดไป</button>
          {:else}
            <button class="btn btn--solid" onclick={completeLesson} disabled={showCompletion}>
              {completed ? 'เรียนจบแล้ว' : 'จบบทเรียน'}
            </button>
          {/if}
        </div>

        {#if showCompletion}
          <div class="done" role="status">
            <div class="done__tick">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12.5l4.5 4.5L19 7.5" /></svg>
            </div>
            <h3>จบบทเรียนแล้ว</h3>
            <p class="done__name">{lesson.meta.title}</p>

            {#if nextLessonMeta}
              <button class="done__next" onclick={goNextLesson}>
                <span class="chip">บทที่ {nextLessonMeta.number}</span>
                <b>{nextLessonMeta.title}</b>
                {#if nextLessonMeta.summary}<small>{nextLessonMeta.summary}</small>{/if}
              </button>
              <div class="done__actions">
                <button class="btn btn--solid btn--sm" onclick={goNextLesson}>ไปบทถัดไป</button>
                <button class="btn btn--line btn--sm" onclick={() => navigate('overview')}>กลับหน้าบทเรียน</button>
              </div>
            {:else}
              <p class="done__name">คุณเรียนครบทุกบทแล้ว</p>
              <div class="done__actions">
                <button class="btn btn--solid btn--sm" onclick={() => { sessionStorage.setItem('scroll-to-done', '1'); navigate('overview'); }}>กลับหน้าบทเรียน</button>
              </div>
            {/if}
          </div>
        {/if}
      </div>
    </div>
  {/if}
</div>
