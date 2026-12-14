<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    className?: string;
    children: Snippet;
  };

  let { children, className }: Props = $props();
</script>

<div class={className || "_view_inset"}>
  {@render children()}
</div>
