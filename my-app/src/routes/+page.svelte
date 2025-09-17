<!-- <h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p> -->

<script lang="ts">
    import GUI from "$lib/gui/gui.svelte";
    import { guiControls } from "$lib/gui/index";
    const gui = guiControls({
        x: 200,
        y: 200,
        r: 100,
        color: "#17191c",
        stroke: "#00ffcc",
        width: 4,
    });

    // gui.subscribe(({ text }) => {
    //   console.log(text);
    // });
</script>

<GUI controls={gui} />

<!-- <pre>
  {JSON.stringify($gui, null, 2)}
</pre> -->

<svg width="800" height="800" viewBox="0 0 400 400">
    <circle
        cx={$gui.x}
        cy={$gui.y}
        r={$gui.r}
        fill={$gui.color}
        stroke={$gui.stroke}
        stroke-width={$gui.width}
    />
</svg>
