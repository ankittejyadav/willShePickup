<script lang="ts">
  import { fade, fly } from "svelte/transition";

  interface HistoryEntry {
    chance: number;
    msg: string;
  }

  interface LotteryResult {
    chance: number;
    message: string;
  }
  const history: Record<number, HistoryEntry> = {
    1: { chance: 0, msg: "She is jetlagged" },
    2: { chance: 0, msg: "She was there for 2 months must still be jetlagged" },
    3: { chance: 0, msg: "Even I dont get out of my jetlags this quick" },
    4: { chance: 0, msg: "Lets give her 1 more day to adjust to the timezone" },
    5: { chance: 0, msg: "Wow she must really love sleeping" },
    6: { chance: 0, msg: "Its saturday duh" },
    7: { chance: 0, msg: "Nothing? It's the weekend though" },
    8: {
      chance: 0,
      msg: "Hey Sorry I am still jet lagged. I pass out at 7pm almost every night ever since I came back from India. Can I call you tomorrow?",
    },
    9: {
      chance: 0,
      msg: "okay thanks --interpretation: she will forget and sleep ofc",
    },
    10: { chance: 0, msg: "Busy" },
    11: { chance: 0, msg: "Still Busy" },
  };

  //States
  let selectedDay: number | null = null;
  let showModel: boolean = false;
  let isSpinning: boolean = false;
  let result: LotteryResult | null = null;
  let displayNum: number = 0;

  function openDay(day: number) {
    selectedDay = day;
    showModel = true;
    result = null;
    displayNum = 0;
  }

  function close() {
    showModel = false;
  }

  function runLottery() {
    if (selectedDay === null) return;
    isSpinning = true;
    let finalScore: number;
    let finalMsg: string;

    // check if this day is in the history
    if (history[selectedDay]) {
      finalScore = history[selectedDay].chance;
      finalMsg = history[selectedDay].msg;
    } else {
      const roll = Math.random();
      if (roll > 0.95) {
        finalScore = 99;
        finalMsg = "The stars have aligned its your lucky day!";
      } else {
        finalScore = Math.floor(Math.random() * 35);
        finalMsg = getFunnyReason(finalScore);
      }
    }

    // spin animation
    let speed = 50;
    let counter = 0;
    const interval = setInterval(() => {
      displayNum = Math.floor(Math.random() * 100);
      counter++;
      if (counter > 15) speed = 150;
      if (counter > 20) {
        clearInterval(interval);
        finishSpin(finalScore, finalMsg);
      }
    }, speed);
  }

  function finishSpin(score: number, msg: string) {
    displayNum = score;
    result = { chance: score, message: msg };
    isSpinning = false;
  }

  function getFunnyReason(score: number): string {
    const reasons = [
      "She is currently rebooting her brain.",
      "Phone is buried under 3 pillows.",
      "She saw it, but the bed is too comfy.",
      "Spam Risk? No, just me again.",
      "Currently charging social battery...",
      "Response unlikely due to lack of caffeine.",
    ];
    return reasons[Math.floor(Math.random() * reasons.length)];
  }
</script>

<main>
  <div class="calendar-wrapper">
    <h1>Will She Pickup?</h1>
    <p class="sub">Click a date to see your luck</p>

    <div class="grid">
      {#each Array.from({ length: 31 }) as _, i}
        <button
          class="day-btn"
          class:has-history={history[i + 1]}
          on:click={() => openDay(i + 1)}
        >
          {i + 1}
        </button>
      {/each}
    </div>
  </div>

  {#if showModel && selectedDay !== null}
    <div class="backdrop" on:click|self={close} transition:fade>
      <div class="modal" transition:fly={{ y: 50 }}>
        <div class="modal-header">
          <h2>December {selectedDay}</h2>
          <button class="close-btn" on:click={close}>&times;</button>
        </div>

        <div class="modal-body">
          {#if !result && !isSpinning}
            <div class="placeholder-icon">🎲</div>
            <p>Calculate chances of her picking up?</p>
            <button class="spin-btn" on:click={runLottery}>
              Try your luck
            </button>
          {:else if isSpinning}
            <div class="spinner-number">{displayNum}%</div>
            <p>Analyzing sleep patterns...</p>
          {:else if result}
            <div
              class="final-number"
              class:fail={result.chance < 10}
              class:mid={result.chance >= 10 && result.chance < 50}
              class:win={result.chance >= 50}
            >
              {displayNum}%
            </div>
            <p class="result-msg">{result.message}</p>
            {#if result.chance < 10}
              <div class="stamp">REJECTED</div>
            {/if}
          {/if}
        </div>
      </div>
    </div>
  {/if}
</main>

<style>
  :global(body) {
    background: #1a1a1a;
    color: #fff;
    font-family: "Courier New", Courier, monospace;
    margin: 0;
    display: flex;
    justify-content: center;
    min-height: 100vh;
  }

  .calendar-wrapper {
    width: 100%;
    max-width: 400px;
    padding: 20px;
    text-align: center;
  }

  h1 {
    color: #00ff41;
    text-transform: uppercase;
    font-size: 1.2rem;
    letter-spacing: 2px;
  }
  .sub {
    color: #888;
    font-size: 0.8rem;
    margin-bottom: 20px;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 10px;
  }

  .day-btn {
    background: #333;
    border: 1px solid #444;
    color: #fff;
    aspect-ratio: 1;
    border-radius: 8px;
    cursor: pointer;
    font-family: inherit;
    transition: 0.2s;
  }

  /* Style for history days if you want them to look subtle */
  .day-btn.has-history {
    /* Currently looks the same as others per your request, 
        but you can add border: 1px solid #555 here if needed */
  }

  .day-btn:hover {
    background: #00ff41;
    color: #000;
    border-color: #00ff41;
  }

  /* MODAL STYLES */
  .backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.8);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 10;
  }

  .modal {
    background: #222;
    width: 300px;
    padding: 20px;
    border-radius: 15px;
    border: 1px solid #444;
    box-shadow: 0 0 30px rgba(0, 255, 65, 0.2);
    text-align: center;
  }

  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
  }
  .close-btn {
    font-size: 24px;
    cursor: pointer;
  }
  .placeholder-icon {
    font-size: 50px;
    margin-bottom: 10px;
  }

  .spin-btn {
    background: #00ff41;
    color: #000;
    border: none;
    padding: 12px 24px;
    border-radius: 50px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 15px;
    width: 100%;
    font-family: inherit;
    text-transform: uppercase;
  }

  .spinner-number {
    font-size: 60px;
    font-weight: bold;
    color: #888;
  }
  .final-number {
    font-size: 60px;
    font-weight: bold;
    margin: 10px 0;
  }
  .final-number.fail {
    color: #ff4757;
  } /* Red */
  .final-number.mid {
    color: #ffa502;
  } /* Orange */
  .final-number.win {
    color: #00ff41;
  } /* Green */

  .result-msg {
    font-size: 14px;
    line-height: 1.4;
    color: #ccc;
    min-height: 40px;
  }

  .stamp {
    color: #ff4757;
    border: 3px solid #ff4757;
    display: inline-block;
    padding: 5px 10px;
    font-size: 20px;
    font-weight: bold;
    transform: rotate(-10deg);
    margin-top: 15px;
    opacity: 0.8;
  }
</style>
