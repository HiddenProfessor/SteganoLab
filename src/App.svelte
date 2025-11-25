<script>
  import Sidebar from './Sidebar.svelte';
  import Encode from './Encode.svelte';
  import Decode from './Decode.svelte';
  import Analyze from './Analyze.svelte';
  import Learn from './Learn.svelte';
  import About from './About.svelte';

  let currentSection = 'Encode';

  function handleNavigate(event) {
    currentSection = event.detail;
  }
</script>

<Sidebar {currentSection} on:navigate={handleNavigate} />
<div class="app-container">
  <main class="main-content">
    {#if currentSection === 'Encode'}
      <Encode />
    {:else if currentSection === 'Decode'}
      <Decode />
    {:else if currentSection === 'Analyze'}
      <Analyze />
    {:else if currentSection === 'Learn'}
      <Learn />
    {:else if currentSection === 'About'}
      <About />
    {/if}
  </main>
</div>
