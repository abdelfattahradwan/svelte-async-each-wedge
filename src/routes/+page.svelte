<script lang="ts">
  function later<T>(value: T): Promise<T> {
    return new Promise((resolve) => {
      setTimeout(() => resolve(value), 20 + Math.random() * 80);
    });
  }

  // Neighbouring groups share items, so keyed rows are kept when `selected` changes.
  function itemsOf(group: number): Array<number> {
    const count = 3 + (group % 6);
    return Array.from(Array(count).keys(), (index) => (group + index) % 50);
  }

  function sleep(milliseconds: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, milliseconds));
  }

  let selected = $state(0);

  function selectNext() {
    selected = (selected + 1) % 40;
  }

  let shown: HTMLElement;
  let result: HTMLElement;

  // Writes to the DOM directly, because a wedged page never renders state changes.
  async function stressTest() {
    result.textContent = "running…";
    for (let press = 0; press < 300; press++) {
      selectNext();
      await sleep(33);
    }
    await sleep(4000);
    const before = shown.textContent;
    selectNext();
    await sleep(3000);
    result.textContent = shown.textContent === before ? "WEDGED" : "OK";
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === "ArrowDown") {
      selectNext();
    }
  }
</script>

<svelte:window onkeydown={handleKeydown} />

<button onclick={stressTest}>Run stress test</button>
<output bind:this={result}></output>
<p>Selected: <strong bind:this={shown}>{selected}</strong></p>

{#each itemsOf(selected) as item (item)}
  {@const first = await later(`${item}/${selected}`)}
  {@const second = await later(`${item}/${selected}`)}
  <pre>{first} {second}</pre>
{/each}
