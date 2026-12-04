<script lang="ts">
  import { listLessons, buildQuiz, type QuizQuestion } from './lessons-api';
  import { isCompleted, resetProgress, getCompletedCount, getCompletedSlugs, getHideCompleted, setHideCompleted } from './progress-store';
  import FlashQuiz from './FlashQuiz.svelte';
  import type { LessonMeta } from './types';

  let { navigate }: { navigate: (to: string) => void } = $props();

  type SectionData = {
    section: string;
    label: string;
    lessons: (LessonMeta & { completed: boolean })[];
  };

  let overview = $state<{ title: string; subtitle: string; description: string; totalLessons: number } | null>(null);
  let sections = $state<SectionData[]>([]);
  let loading = $state(true);
  let error = $state<string | null>(null);
  let collapsedSections = $state<Set<string>>(new Set());

  // Search & filter state
  let searchQuery = $state('');
  let hideCompleted = $state(getHideCompleted());

  const filteredSections = $derived.by(() => {
    const q = searchQuery.trim().toLowerCase();
    let result = sections;

    // Apply completed filter
    if (hideCompleted) {
      result = result
        .map((s) => ({
          ...s,
          lessons: s.lessons.filter((l) => !l.completed),
        }))
        .filter((s) => s.lessons.length > 0);
    }

    // Apply search filter
    if (q) {
      result = result
        .map((s) => ({
          ...s,
          lessons: s.lessons.filter(
            (l) =>
              l.title.toLowerCase().includes(q) ||
              l.summary.toLowerCase().includes(q) ||
              (l.titleEn && l.titleEn.toLowerCase().includes(q)) ||
              s.label.toLowerCase().includes(q),
          ),
        }))
        .filter((s) => s.lessons.length > 0);
    }

    return result;
  });

  const totalFiltered = $derived(filteredSections.reduce((sum, s) => sum + s.lessons.length, 0));
  const isSearching = $derived(searchQuery.trim().length > 0);

  // Quiz state
  let showQuiz = $state(false);
  let quizQuestions = $state<QuizQuestion[]>([]);

  function startQuiz() {
    const completed = getCompletedSlugs();
    if (completed.length === 0) return;
    quizQuestions = buildQuiz(completed, 5);
    if (quizQuestions.length > 0) {
      showQuiz = true;
    }
  }

  function closeQuiz() {
    showQuiz = false;
    quizQuestions = [];
  }

  // Synchronous data load from prebuilt static data
  try {
    const data = listLessons();
    overview = data.overview;
    sections = data.sections.map((s) => ({
      ...s,
      lessons: s.lessons.map((l) => ({ ...l, completed: isCompleted(l.slug) })),
    }));
    loading = false;
  } catch (e: any) {
    error = e.message;
    loading = false;
  }

  const allLessons = $derived(sections.flatMap(s => s.lessons));
  let completedCount = $state(getCompletedCount());
  const nextLesson = $derived(allLessons.find((l) => !l.completed) ?? null);
  const progressPercent = $derived(allLessons.length > 0 ? Math.round((completedCount / allLessons.length) * 100) : 0);

  function toggleSection(section: string) {
    const next = new Set(collapsedSections);
    if (next.has(section)) next.delete(section); else next.add(section);
    collapsedSections = next;
  }

  async function handleReset() {
    resetProgress();
    setHideCompleted(false);
    hideCompleted = false;
    completedCount = 0;
    sections = sections.map(s => ({
      ...s,
      lessons: s.lessons.map(l => ({ ...l, completed: false })),
    }));
    showQuiz = false;
    quizQuestions = [];
  }

  // Auto-scroll to graduation card when arriving from completing the last lesson
  $effect(() => {
    if (completedCount === allLessons.length && allLessons.length > 0) {
      const shouldScroll = sessionStorage.getItem('scroll-to-done');
      if (shouldScroll === '1') {
        sessionStorage.removeItem('scroll-to-done');
        // Wait for DOM render
        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            document.getElementById('all-done')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
          });
        });
      }
    }
  });
</script>

<div class="wrap ov">
  {#if loading}
    <div class="loading"><div class="spin" role="status" aria-label="กำลังโหลดบทเรียน"></div></div>
  {:else if error}
    <div class="alert" role="alert">เกิดข้อผิดพลาด: {error}</div>
  {:else if overview}
    <div class="ov__hero">
      <div>
        <p class="eyebrow">บทเรียนทั้งหมด</p>
        <h1 class="ov__title">ลองคิดก่อน แล้วค่อยอ่านเฉลย</h1>
        <p class="ov__sub">{overview.totalLessons} บทเรียน แต่ละบทเริ่มจากโจทย์ให้คุณเลือกคำตอบ แล้วจึงอธิบายว่าทำไมแต่ละทางถูกหรือพลาด</p>
      </div>

      <div class="progress-card">
        <div class="progress-card__top">
          <span class="progress-card__pct">{progressPercent}%</span>
          <span class="progress-card__count">{completedCount} / {overview.totalLessons} บท</span>
        </div>
        <div class="bar" role="progressbar" aria-valuenow={progressPercent} aria-valuemin="0" aria-valuemax="100" aria-label="ความคืบหน้า">
          <i style="width: {progressPercent}%"></i>
        </div>
        <div class="progress-card__actions">
          {#if nextLesson}
            <button class="btn btn--solid btn--sm" onclick={() => navigate(`lesson/${nextLesson.slug}`)}>
              {completedCount > 0 ? 'เรียนต่อ' : 'เริ่มเรียน'}
            </button>
          {/if}
          {#if completedCount > 0}
            <button class="btn btn--line btn--sm" onclick={startQuiz}>Quiz ทบทวน</button>
            <button class="btn btn--ghost btn--danger btn--sm" onclick={handleReset}>รีเซ็ต</button>
          {/if}
        </div>
      </div>
    </div>

    <div class="tools">
      <div class="search">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
          <circle cx="11" cy="11" r="7" /><path d="M20 20l-3.5-3.5" />
        </svg>
        <label class="sr-only" for="q">ค้นหาบทเรียน</label>
        <input id="q" bind:value={searchQuery} type="text" placeholder="ค้นหาชื่อบท เนื้อหา หรือหัวข้อ" autocomplete="off" />
        {#if isSearching}
          <button onclick={() => (searchQuery = '')} aria-label="ล้างการค้นหา">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true"><path d="M18 6L6 18M6 6l12 12" /></svg>
          </button>
        {/if}
      </div>
      {#if isSearching}
        <span class="found">พบ {totalFiltered} จาก {allLessons.length} บท</span>
      {:else if completedCount > 0}
        <label class="check">
          <input type="checkbox" bind:checked={hideCompleted} onchange={() => setHideCompleted(hideCompleted)} />
          ซ่อนบทที่เรียนแล้ว ({completedCount})
        </label>
      {/if}
    </div>

    {#if completedCount === allLessons.length && allLessons.length > 0 && totalFiltered > 0}
      <div id="all-done" class="empty" style="margin-bottom: 40px">
        <h3>เรียนครบทุกบทแล้ว</h3>
        <p>คุณเรียนจบ {allLessons.length} บทแล้ว กลับมาทบทวนด้วย Quiz ได้เสมอ</p>
        <button class="btn btn--solid btn--sm" onclick={startQuiz}>Quiz ทบทวน</button>
      </div>
    {/if}

    {#if totalFiltered === 0}
      <div id="all-done" class="empty">
        <h3>{isSearching ? 'ไม่พบบทเรียนที่ค้นหา' : 'เรียนครบทุกบทแล้ว'}</h3>
        <p>{isSearching ? 'ลองใช้คำอื่น หรือดูบทเรียนทั้งหมด' : `คุณเรียนจบ ${allLessons.length} บทแล้ว กลับมาทบทวนด้วย Quiz ได้เสมอ`}</p>
        {#if isSearching}
          <button class="btn btn--line btn--sm" onclick={() => (searchQuery = '')}>แสดงทั้งหมด</button>
        {:else}
          <button class="btn btn--line btn--sm" onclick={() => { hideCompleted = false; setHideCompleted(false); }}>แสดงทุกบท</button>
        {/if}
      </div>
    {/if}

    {#each filteredSections as section (section.section)}
      {@const sectionDone = section.lessons.filter((l) => l.completed).length}
      {@const open = !collapsedSections.has(section.section) || isSearching}

      <section class="group" aria-labelledby="g-{section.section}">
        <button class="group__head" onclick={() => toggleSection(section.section)} aria-expanded={open}>
          <svg class="group__chev" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 6l6 6-6 6" /></svg>
          <h2 class="group__name" id="g-{section.section}">{section.label}</h2>
          <span class="group__count">{sectionDone} / {section.lessons.length}</span>
        </button>

        {#if open}
          <div class="grid">
            {#each section.lessons as lesson (lesson.slug)}
              <button class="lcard" class:lcard--done={lesson.completed} onclick={() => navigate(`lesson/${lesson.slug}`)}>
                <span class="lcard__top">
                  <span class="chip">บทที่ {lesson.number}</span>
                  {#if lesson.completed}<span class="chip chip--ok">เรียนแล้ว</span>{/if}
                </span>
                <span class="lcard__title">{lesson.title}</span>
                {#if lesson.summary}<span class="lcard__sum">{lesson.summary}</span>{/if}
              </button>
            {/each}
          </div>
        {/if}
      </section>
    {/each}
  {/if}
</div>

<!-- Quiz overlay -->
{#if showQuiz && quizQuestions.length > 0}
  <FlashQuiz questions={quizQuestions} onClose={closeQuiz} />
{/if}
