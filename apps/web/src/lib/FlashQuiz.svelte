<script lang="ts">
  import type { QuizQuestion } from './lessons-api';

  let {
    questions,
    onClose,
  }: {
    questions: QuizQuestion[];
    onClose: () => void;
  } = $props();

  let currentIndex = $state(0);
  let selectedOption = $state<number | null>(null);
  let answered = $state(false);
  let score = $state(0);
  let finished = $state(false);
  let exiting = $state(false);

  const total = $derived(questions.length);
  const current = $derived(questions[currentIndex]);
  const progress = $derived(((currentIndex + (answered ? 1 : 0)) / total) * 100);

  function selectOption(index: number) {
    if (answered) return;
    selectedOption = index;
    answered = true;
    if (current.options[index].correct) {
      score++;
    }
  }

  function nextQuestion() {
    if (currentIndex < total - 1) {
      currentIndex++;
      selectedOption = null;
      answered = false;
    } else {
      finished = true;
    }
  }

  function handleClose() {
    exiting = true;
    setTimeout(() => onClose(), 200);
  }

  function handleKeydown(e: KeyboardEvent) {
    if (finished || exiting) return;
    if (!answered) {
      const num = parseInt(e.key);
      if (num >= 1 && num <= current.options.length) {
        selectOption(num - 1);
      }
    } else {
      if (e.key === 'Enter' || e.key === ' ' || e.key === 'ArrowRight') {
        e.preventDefault();
        nextQuestion();
      }
    }
    if (e.key === 'Escape') handleClose();
  }
</script>

<svelte:window onkeydown={handleKeydown} />

<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
<div class="modal" class:is-exit={exiting} onclick={handleClose}>
  <div class="modal__card" role="dialog" aria-modal="true" aria-label="Quiz ทบทวน" tabindex="-1" onclick={(e: MouseEvent) => e.stopPropagation()} onkeydown={() => {}}>
    <div class="modal__head">
      <h2>Quiz ทบทวน <span class="chip chip--accent">{total} ข้อ</span></h2>
      <button class="icon-btn" onclick={handleClose} aria-label="ปิด">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M18 6L6 18M6 6l12 12" /></svg>
      </button>
    </div>
    <div class="bar" aria-hidden="true"><i style="width: {progress}%"></i></div>

    {#if !finished}
      <div class="modal__body">
        <p class="quiz__where">ข้อ {currentIndex + 1} จาก {total} · {current.lessonTitle}</p>
        <div class="quiz__q prose">{@html current.question}</div>

        <div class="opts">
          {#each current.options as option, i}
            <button
              class="opt"
              class:is-correct={answered && option.correct}
              class:is-incorrect={answered && selectedOption === i && !option.correct}
              class:is-dim={answered && !option.correct && selectedOption !== i}
              onclick={() => selectOption(i)}
              disabled={answered}
            >
              <i>{String.fromCharCode(65 + i)}</i>
              <span>{option.text}</span>
            </button>
          {/each}
        </div>

        {#if answered}
          {@const right = current.options[selectedOption!].correct}
          <div class="verdict" class:verdict--correct={right} class:verdict--incorrect={!right} role="status">
            {right ? 'ถูกต้อง' : 'ยังไม่ใช่ ลองดูข้อที่เป็นสีเขียว'}
          </div>
        {/if}
      </div>

      <div class="modal__foot">
        <small>{answered ? 'กด Enter หรือ → เพื่อข้อต่อไป' : 'กด 1 ถึง 4 เพื่อเลือกคำตอบ'}</small>
        <button class="btn btn--solid btn--sm" onclick={nextQuestion} disabled={!answered}>
          {currentIndex < total - 1 ? 'ข้อต่อไป' : 'ดูผลลัพธ์'}
        </button>
      </div>
    {:else}
      <div class="modal__body quiz__result">
        <div class="quiz__score">{score}<small> / {total}</small></div>
        <p class="quiz__msg">
          {score === total ? 'ตอบถูกทุกข้อ' : score >= total * 0.7 ? 'ทำได้ดี พลาดไม่กี่ข้อ' : score >= total * 0.4 ? 'ผ่านครึ่งทางแล้ว ลองทบทวนบทที่พลาด' : 'ลองกลับไปอ่านบทเรียนอีกรอบ แล้วมาทำใหม่'}
        </p>
        <div class="bar" style="border-radius: 99px; height: 6px; max-width: 220px; margin: 0 auto"><i style="width: {(score / total) * 100}%"></i></div>
        <div class="quiz__list">
          {#each questions as q, i}
            <div><i>{i + 1}</i><span class="prose" style="font-size: 14px; line-height: 1.6">{@html q.question}</span></div>
          {/each}
        </div>
      </div>

      <div class="modal__foot" style="justify-content: center">
        <button class="btn btn--line btn--sm" onclick={handleClose}>ปิด</button>
        {#if score < total}
          <button class="btn btn--solid btn--sm" onclick={() => { currentIndex = 0; selectedOption = null; answered = false; score = 0; finished = false; }}>ลองใหม่</button>
        {/if}
      </div>
    {/if}
  </div>
</div>
