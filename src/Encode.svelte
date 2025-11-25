<script>
  import PixelVisualizer from './PixelVisualizer.svelte';

  let imageFile = null;
  let imagePreview = null;
  let payloadType = 'text'; // 'text' or 'file'
  let payloadText = '';
  let payloadFile = null;
  let password = '';
  let embeddingMode = 'sequential'; // 'sequential' or 'password'
  let capacity = 0;
  let payloadSize = 0;
  let encodedImage = null;
  let feedback = '';
  let isProcessing = false;
  let showVisualizer = true;
  

  function resetAll() {
    imageFile = null;
    imagePreview = null;
    payloadType = 'text';
    payloadText = '';
    payloadFile = null;
    password = '';
    embeddingMode = 'sequential';
    capacity = 0;
    payloadSize = 0;
    encodedImage = null;
    feedback = '';
    isProcessing = false;
    showVisualizer = true;
  }

  async function handleImageUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    
    if (!file.type.match('image/png')) {
      feedback = '⚠️ Please upload a PNG image';
      return;
    }

    imageFile = file;
    imagePreview = URL.createObjectURL(file);
    await calculateCapacity();
    feedback = '';
  }

  async function calculateCapacity() {
    if (!imageFile) return;

    return new Promise((resolve) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement('canvas');
        canvas.width = img.width;
        canvas.height = img.height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0);
        
        const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
        const totalPixels = imageData.data.length / 4; // RGBA
        const availableBits = totalPixels * 3; // RGB channels only (skip alpha)
        capacity = Math.floor(availableBits / 8); // Convert to bytes
        
        updatePayloadSize();
        resolve();
      };
      img.src = imagePreview;
    });
  }

  function updatePayloadSize() {
    if (payloadType === 'text') {
      const encoder = new TextEncoder();
      payloadSize = encoder.encode(payloadText).length;
    } else if (payloadFile) {
      payloadSize = payloadFile.size;
    }
  }

  function handlePayloadTextChange() {
    updatePayloadSize();
  }

  function handlePayloadFileUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    payloadFile = file;
    updatePayloadSize();
  }

  async function encode() {
    if (!imageFile) {
      feedback = '⚠️ Please upload a PNG image';
      return;
    }

    if (payloadType === 'text' && !payloadText) {
      feedback = '⚠️ Please enter a payload message';
      return;
    }

    if (payloadType === 'file' && !payloadFile) {
      feedback = '⚠️ Please upload a payload file';
      return;
    }

    if (payloadSize > capacity) {
      feedback = `⚠️ Payload too large! Maximum: ${capacity} bytes, Current: ${payloadSize} bytes`;
      return;
    }

    if (embeddingMode === 'password' && !password) {
      feedback = '⚠️ Password is required for password-based embedding';
      return;
    }

    isProcessing = true;
    feedback = '⏳ Encoding...';

    try {
      // Get payload as bytes
      let payloadBytes;
      if (payloadType === 'text') {
        const encoder = new TextEncoder();
        payloadBytes = encoder.encode(payloadText);
      } else {
        payloadBytes = new Uint8Array(await payloadFile.arrayBuffer());
      }

      // Load image and get pixel data
      const img = new Image();
      img.src = imagePreview;
      await new Promise(resolve => img.onload = resolve);

      const canvas = document.createElement('canvas');
      canvas.width = img.width;
      canvas.height = img.height;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0);

      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
      const pixels = imageData.data;

      // Convert payload to bit array
      const payloadBits = [];
      for (let byte of payloadBytes) {
        for (let i = 7; i >= 0; i--) {
          payloadBits.push((byte >> i) & 1);
        }
      }

      // Add payload length header (32 bits)
      const lengthBits = [];
      for (let i = 31; i >= 0; i--) {
        lengthBits.push((payloadBits.length >> i) & 1);
      }
      const fullPayload = [...lengthBits, ...payloadBits];

      // Generate embedding positions
      const positions = generatePositions(pixels.length / 4, fullPayload.length, password, embeddingMode);

      // Embed bits
      for (let i = 0; i < fullPayload.length; i++) {
        const pos = positions[i];
        const pixelIndex = Math.floor(pos / 3) * 4; // Skip alpha channel
        const channelOffset = pos % 3; // R, G, or B
        const dataIndex = pixelIndex + channelOffset;
        
        // Clear LSB and set new bit
        pixels[dataIndex] = (pixels[dataIndex] & 0xFE) | fullPayload[i];
      }

      // Write back to canvas
      ctx.putImageData(imageData, 0, 0);
      encodedImage = canvas.toDataURL('image/png');
      
      feedback = '✅ Encoding complete! Download your steganographic image below.';
      isProcessing = false;
    } catch (error) {
      feedback = `❌ Error: ${error.message}`;
      isProcessing = false;
    }
  }

  function generatePositions(totalPixels, bitsNeeded, pwd, mode) {
    let positions = [];
    const maxPositions = totalPixels * 3; // RGB channels

    if (mode === 'sequential') {
      for (let i = 0; i < bitsNeeded; i++) {
        positions.push(i);
      }
    } else {
      // Password-based PRNG (Fisher-Yates shuffle)
      const seed = hashPassword(pwd);
      const rng = seededRandom(seed);
      
      // Create array of all available positions
      const availableArray = Array.from({ length: maxPositions }, (_, i) => i);
      
      // Shuffle using Fisher-Yates and take first bitsNeeded positions
      for (let i = 0; i < bitsNeeded; i++) {
        const j = i + Math.floor(rng() * (availableArray.length - i));
        [availableArray[i], availableArray[j]] = [availableArray[j], availableArray[i]];
      }
      
      // Take first bitsNeeded positions
      positions = availableArray.slice(0, bitsNeeded);
    }

    return positions;
  }

  function hashPassword(pwd) {
    // Simple hash function (for demo; in production use SHA-256)
    let hash = 0;
    for (let i = 0; i < pwd.length; i++) {
      const char = pwd.charCodeAt(i);
      hash = ((hash << 5) - hash) + char;
      hash = hash & hash;
    }
    return Math.abs(hash);
  }

  function seededRandom(seed) {
    let state = seed;
    return function() {
      state = (state * 1664525 + 1013904223) % 4294967296;
      return state / 4294967296;
    };
  }

  function downloadImage() {
    const link = document.createElement('a');
    link.download = 'stego-image.png';
    link.href = encodedImage;
    link.click();
  }
</script>

<section>
  <h2>Encode</h2>
  <p>Hide your message within an image using advanced LSB steganography.</p>

  <div class="card">
    <label class="upload-label">
      <span class="label-text">PNG Image</span>
      <input type="file" accept="image/png" on:change={handleImageUpload} />
    </label>

    {#if imagePreview}
      <div class="preview">
        <img src={imagePreview} alt="Original" />
        <p class="capacity-info">Capacity: {capacity} bytes</p>
      </div>
    {/if}
  </div>

  <div class="card">
    <label class="label-text">Payload Type</label>
    <div class="radio-group">
      <label>
        <input type="radio" bind:group={payloadType} value="text" />
        Text
      </label>
      <label>
        <input type="radio" bind:group={payloadType} value="file" />
        File
      </label>
    </div>

    {#if payloadType === 'text'}
      <textarea 
        bind:value={payloadText} 
        on:input={handlePayloadTextChange}
        placeholder="Enter your secret message..."
        rows="6"
      ></textarea>
    {:else}
      <input type="file" on:change={handlePayloadFileUpload} />
    {/if}

    {#if payloadSize > 0}
      <p class="size-info">
        Payload size: {payloadSize} bytes
        {#if capacity > 0}
          ({Math.round(payloadSize / capacity * 100)}% of capacity)
        {/if}
      </p>
    {/if}
  </div>

  <div class="card">
    <label class="label-text">Embedding Mode</label>
    <div class="radio-group">
      <label>
        <input type="radio" bind:group={embeddingMode} value="sequential" />
        Sequential
      </label>
      <label>
        <input type="radio" bind:group={embeddingMode} value="password" />
        Password-based
      </label>
    </div>

    {#if embeddingMode === 'password'}
      <input 
        type="password" 
        bind:value={password} 
        placeholder="Enter password..."
        class="password-input"
      />
      <p class="warning">
        ⚠️ Password randomizes embedding positions but does NOT encrypt your data. 
        Use only for educational purposes.
      </p>
    {/if}
  </div>

  <div class="action-buttons">
    <button class="encode-btn" on:click={encode} disabled={isProcessing}>
      {isProcessing ? 'Encoding...' : 'Encode Message'}
    </button>
    <button class="reset-btn" on:click={resetAll}>
      Reset
    </button>
  </div>

  {#if feedback}
    <p class="feedback">{feedback}</p>
  {/if}

  {#if encodedImage}
    <div class="card result">
      <h3>Encoded Image</h3>
      
      <div class="comparison">
        <div class="comparison-item">
          <p class="comparison-label">Original</p>
          <img src={imagePreview} alt="Original" />
        </div>
        <div class="comparison-item">
          <p class="comparison-label">Encoded (Stego)</p>
          <img src={encodedImage} alt="Encoded" />
        </div>
      </div>

      <div class="visual-info">
        <p>✨ The images look identical to the human eye, but the encoded version contains your hidden message in the least significant bits of each pixel.</p>
      </div>

      <div class="action-buttons">
        <button class="download-btn" on:click={downloadImage}>
          Download Stego Image
        </button>
        <button class="visualizer-btn" on:click={() => showVisualizer = !showVisualizer}>
          {showVisualizer ? 'Hide' : 'Show'} Pixel Analysis
        </button>
      </div>

      <PixelVisualizer 
        originalImage={imagePreview} 
        encodedImage={encodedImage} 
        bind:visible={showVisualizer}
      />
    </div>
  {/if}
</section>

<style>
  .upload-label {
    display: block;
    margin-bottom: 1.5rem;
  }

  .label-text {
    display: block;
    font-size: 0.95rem;
    font-weight: 500;
    margin-bottom: 0.5rem;
    color: #0a0a0a;
  }

  input[type="file"] {
    display: block;
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
  }

  .preview {
    margin-top: 1.5rem;
  }

  .preview img {
    max-width: 100%;
    max-height: 300px;
    border-radius: 4px;
  }

  .capacity-info {
    margin-top: 0.5rem;
    font-size: 0.9rem;
    color: #666;
  }

  .radio-group {
    display: flex;
    gap: 1.5rem;
    margin: 1rem 0;
  }

  .radio-group label {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 1rem;
    cursor: pointer;
  }

  textarea {
    width: 100%;
    padding: 1rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    font-family: inherit;
    resize: vertical;
    margin-top: 1rem;
  }

  .password-input {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    margin-top: 1rem;
  }

  .warning {
    margin-top: 1rem;
    padding: 1rem;
    background: #fff3cd;
    border-radius: 4px;
    font-size: 0.9rem;
    color: #856404;
  }

  .size-info {
    margin-top: 1rem;
    font-size: 0.9rem;
    color: #666;
  }

  section > .action-buttons {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 1rem;
    margin-top: 2rem;
  }

  .encode-btn {
    padding: 1.25rem;
    background: #0a0a0a;
    color: #fff;
    border: none;
    border-radius: 4px;
    font-size: 1.125rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .encode-btn:hover:not(:disabled) {
    background: #333;
    transform: translateY(-2px);
  }

  .encode-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .reset-btn {
    padding: 1.25rem 2rem;
    background: #f5f5f5;
    color: #181818;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1.125rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    white-space: nowrap;
  }

  .reset-btn:hover {
    background: #e0e0e0;
    border-color: #ccc;
    transform: translateY(-2px);
  }

  .feedback {
    margin-top: 1.5rem;
    padding: 1rem;
    background: #f5f5f5;
    border-radius: 4px;
    text-align: center;
    font-weight: 500;
  }

  .result {
    margin-top: 2rem;
  }

  .result h3 {
    font-size: 1.5rem;
    font-weight: 500;
    margin-bottom: 1.5rem;
  }

  .result img {
    max-width: 100%;
    max-height: 400px;
    border-radius: 4px;
    margin-bottom: 1.5rem;
  }

  .action-buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  .download-btn, .visualizer-btn {
    padding: 1rem;
    background: #0a0a0a;
    color: #fff;
    border: none;
    border-radius: 4px;
    font-size: 1rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .download-btn:hover, .visualizer-btn:hover {
    background: #333;
  }

  .visualizer-btn {
    background: #667eea;
  }

  .visualizer-btn:hover {
    background: #5568d3;
  }

  .comparison {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-bottom: 2rem;
  }

  .comparison-item {
    text-align: center;
  }

  .comparison-label {
    font-size: 0.95rem;
    font-weight: 500;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .comparison-item img {
    max-width: 100%;
    border-radius: 4px;
    border: 1px solid #e0e0e0;
  }

  .visual-info {
    margin-bottom: 2rem;
    padding: 1.5rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border-radius: 4px;
    color: white;
  }

  .visual-info p {
    margin: 0;
    font-size: 1rem;
    line-height: 1.6;
    color: white;
  }

  @media (max-width: 768px) {
    .comparison {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    .action-buttons {
      grid-template-columns: 1fr;
    }
  }
</style>
