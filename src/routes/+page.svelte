<script lang="ts">
import { SvelteFlowProvider } from "@xyflow/svelte";
import Diagram from "./Diagram.svelte";

</script>

<main>
    <SvelteFlowProvider>
        <Diagram />
    </SvelteFlowProvider>
</main>

<style lang="scss">
    main {
        width: 100vw;
        height: 100vh;
    }
</style>
