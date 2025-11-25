<script>
  import { createEventDispatcher } from 'svelte';
  export let currentSection = "Encode";
  
  const sections = [
    { name: "Encode", icon: "🔒" },
    { name: "Decode", icon: "🔓" },
    { name: "Analyze", icon: "🧪" },
    { name: "Learn", icon: "📚" },
    { name: "About", icon: "ℹ️" }
  ];
  
  const dispatch = createEventDispatcher();
  let menuOpen = false;

  function toggleMenu() {
    menuOpen = !menuOpen;
  }

  function navigate(sectionName) {
    dispatch('navigate', sectionName);
    menuOpen = false;
  }
</script>

<div class="navbar">
  <a class="logo" href="#" on:click={() => navigate('Encode')} tabindex="0" aria-label="Go to home">SteganoLab</a>
  <button class="hamburger {menuOpen ? 'open' : ''}" on:click={toggleMenu} aria-label="Menu">
    <span></span>
    <span></span>
    <span></span>
  </button>
</div>

<div class="menu-overlay {menuOpen ? 'open' : ''}">
  <nav>
    {#each sections as section}
      <button
        class="menu-btn {currentSection === section.name ? 'active' : ''}"
        on:click={() => navigate(section.name)}
        tabindex="0"
      >
        <span class="icon">{section.icon}</span>
        {section.name}
      </button>
    {/each}
  </nav>
</div>
