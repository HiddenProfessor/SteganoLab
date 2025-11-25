<script>
  let imageFile = null;
  let imagePreview = null;
  let password = '';
  let embeddingMode = 'sequential';
  let decodedPayload = null;
  let decodedText = '';
  let feedback = '';
  let isProcessing = false;
  let payloadType = 'unknown';

  function resetAll() {
    imageFile = null;
    imagePreview = null;
    password = '';
    embeddingMode = 'sequential';
    decodedPayload = null;
    decodedText = '';
    feedback = '';
    isProcessing = false;
    payloadType = 'unknown';
  }

  function handleImageUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    
    if (!file.type.match('image/png')) {
      feedback = '⚠️ Please upload a PNG image';
      return;
    }

    imageFile = file;
    imagePreview = URL.createObjectURL(file);
    decodedPayload = null;
    decodedText = '';
    feedback = '';
  }

  async function decode() {
    if (!imageFile) {
      feedback = '⚠️ Please upload a PNG image';
      return;
    }

    if (embeddingMode === 'password' && !password) {
      feedback = '⚠️ Password is required for password-based decoding';
      return;
    }

    isProcessing = true;
    feedback = '⏳ Decoding...';

    try {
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

      // Generate extraction positions (must match encoding)
      const positions = generatePositions(pixels.length / 4, 32, password, embeddingMode);

      // Extract length header (32 bits)
      let lengthBits = [];
      for (let i = 0; i < 32; i++) {
        const pos = positions[i];
        const pixelIndex = Math.floor(pos / 3) * 4;
        const channelOffset = pos % 3;
        const dataIndex = pixelIndex + channelOffset;
        lengthBits.push(pixels[dataIndex] & 1);
      }

      // Convert length bits to number
      let payloadLength = 0;
      for (let i = 0; i < 32; i++) {
        payloadLength = (payloadLength << 1) | lengthBits[i];
      }

      if (payloadLength <= 0 || payloadLength > pixels.length * 3) {
        feedback = '❌ No valid payload found. Wrong password or no data embedded.';
        isProcessing = false;
        return;
      }

      // Generate positions for full payload
      const fullPositions = generatePositions(pixels.length / 4, 32 + payloadLength, password, embeddingMode);

      // Extract payload bits
      let payloadBits = [];
      for (let i = 32; i < 32 + payloadLength; i++) {
        const pos = fullPositions[i];
        const pixelIndex = Math.floor(pos / 3) * 4;
        const channelOffset = pos % 3;
        const dataIndex = pixelIndex + channelOffset;
        payloadBits.push(pixels[dataIndex] & 1);
      }

      // Convert bits to bytes
      const payloadBytes = [];
      for (let i = 0; i < payloadBits.length; i += 8) {
        let byte = 0;
        for (let j = 0; j < 8 && i + j < payloadBits.length; j++) {
          byte = (byte << 1) | payloadBits[i + j];
        }
        payloadBytes.push(byte);
      }

      decodedPayload = new Uint8Array(payloadBytes);

      // Try to decode as text
      try {
        const decoder = new TextDecoder('utf-8', { fatal: true });
        decodedText = decoder.decode(decodedPayload);
        payloadType = 'text';
        feedback = '✅ Decoding complete! Text message extracted.';
      } catch {
        // Not valid UTF-8, treat as binary
        payloadType = 'binary';
        feedback = '✅ Decoding complete! Binary data extracted.';
      }

      isProcessing = false;
    } catch (error) {
      feedback = `❌ Error: ${error.message}`;
      isProcessing = false;
    }
  }

  function generatePositions(totalPixels, bitsNeeded, pwd, mode) {
    const positions = [];
    const maxPositions = totalPixels * 3;

    if (mode === 'sequential') {
      for (let i = 0; i < bitsNeeded; i++) {
        positions.push(i);
      }
    } else {
      // Password-based PRNG (must match encoder)
      const seed = hashPassword(pwd);
      const rng = seededRandom(seed);
      const available = new Set(Array.from({ length: maxPositions }, (_, i) => i));
      
      for (let i = 0; i < bitsNeeded; i++) {
        const availableArray = Array.from(available);
        const randomIndex = Math.floor(rng() * availableArray.length);
        const pos = availableArray[randomIndex];
        positions.push(pos);
        available.delete(pos);
      }
    }

    return positions;
  }

  function hashPassword(pwd) {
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

  function downloadPayload() {
    const blob = new Blob([decodedPayload], { type: 'application/octet-stream' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.download = payloadType === 'text' ? 'decoded-message.txt' : 'decoded-payload.bin';
    link.href = url;
    link.click();
    URL.revokeObjectURL(url);
  }

  function copyToClipboard() {
    if (payloadType === 'text') {
      navigator.clipboard.writeText(decodedText);
      feedback = '✅ Text copied to clipboard!';
    }
  }
</script>

<section>
  <h2>Decode</h2>
  <p>Extract hidden messages from steganographic images with precision.</p>

  <div class="card">
    <label class="upload-label">
      <span class="label-text">Stego PNG Image</span>
      <input type="file" accept="image/png" on:change={handleImageUpload} />
    </label>

    {#if imagePreview}
      <div class="preview">
        <img src={imagePreview} alt="Stego" />
      </div>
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
        placeholder="Enter password used during encoding..."
        class="password-input"
      />
      <p class="info">
        ℹ️ Use the same password that was used during encoding.
      </p>
    {/if}
  </div>

  <div class="action-buttons">
    <button class="decode-btn" on:click={decode} disabled={isProcessing}>
      {isProcessing ? 'Decoding...' : 'Decode Message'}
    </button>
    <button class="reset-btn" on:click={resetAll}>
      Reset
    </button>
  </div>

  {#if feedback}
    <p class="feedback">{feedback}</p>
  {/if}

  {#if decodedPayload}
    <div class="card result">
      <h3>✓ Decoding Complete</h3>

      <div class="decode-explanation">
        <h4>What We Just Did</h4>
        <p>
          We successfully extracted your hidden message from the image by reading the <strong>least significant bits</strong> 
          from pixel color channels. Here's how the extraction process worked:
        </p>
      </div>

      <div class="extraction-process">
        <h4>Extraction Process</h4>
        <div class="process-timeline">
          <div class="timeline-step">
            <div class="step-number">1</div>
            <div class="step-content">
              <strong>Load Image</strong>
              <p>Opened the steganographic image and accessed pixel data via Canvas API</p>
            </div>
          </div>
          <div class="timeline-step">
            <div class="step-number">2</div>
            <div class="step-content">
              <strong>Extract Length Header</strong>
              <p>Read the first 32 bits to determine payload size: <strong>{decodedPayload.length} bytes</strong></p>
            </div>
          </div>
          <div class="timeline-step">
            <div class="step-number">3</div>
            <div class="step-content">
              <strong>Read LSB Values</strong>
              <p>Extracted the least significant bit from {embeddingMode === 'sequential' ? 'sequential pixels' : 'password-determined positions'}</p>
            </div>
          </div>
          <div class="timeline-step">
            <div class="step-number">4</div>
            <div class="step-content">
              <strong>Reconstruct Message</strong>
              <p>Converted binary bits back into bytes, then decoded as {payloadType === 'text' ? 'UTF-8 text' : 'binary data'}</p>
            </div>
          </div>
        </div>
      </div>

      <div class="technical-details">
        <h4>Technical Details</h4>
        <div class="detail-grid">
          <div class="detail-item">
            <span class="detail-label">Embedding Mode</span>
            <span class="detail-value">{embeddingMode === 'sequential' ? 'Sequential' : 'Password-based'}</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">Payload Size</span>
            <span class="detail-value">{decodedPayload.length.toLocaleString()} bytes</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">Bits Extracted</span>
            <span class="detail-value">{(decodedPayload.length * 8).toLocaleString()} bits</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">Payload Type</span>
            <span class="detail-value">{payloadType === 'text' ? 'Text (UTF-8)' : 'Binary'}</span>
          </div>
        </div>
      </div>

      <div class="lsb-extraction-demo">
        <h4>LSB Extraction Example</h4>
        <p class="demo-intro">Here's how we extracted bits from a sample pixel:</p>
        <div class="extraction-example">
          <div class="pixel-values">
            <div class="value-row">
              <span class="channel-name">Red:</span>
              <div class="binary-display">
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit">0</span>
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit">0</span>
                <span class="bit lsb">1</span>
                <span class="arrow-right">→</span>
                <span class="extracted-bit">1</span>
              </div>
            </div>
            <div class="value-row">
              <span class="channel-name">Green:</span>
              <div class="binary-display">
                <span class="bit">1</span>
                <span class="bit">0</span>
                <span class="bit">0</span>
                <span class="bit">1</span>
                <span class="bit">0</span>
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit lsb">0</span>
                <span class="arrow-right">→</span>
                <span class="extracted-bit">0</span>
              </div>
            </div>
            <div class="value-row">
              <span class="channel-name">Blue:</span>
              <div class="binary-display">
                <span class="bit">0</span>
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit">0</span>
                <span class="bit">0</span>
                <span class="bit">1</span>
                <span class="bit">1</span>
                <span class="bit lsb">1</span>
                <span class="arrow-right">→</span>
                <span class="extracted-bit">1</span>
              </div>
            </div>
          </div>
          <p class="extraction-note">
            <strong>Result: "101"</strong> — Each pixel's RGB channels contribute 3 bits. We collected these bits in sequence and reconstructed your message one byte at a time (8 bits = 1 byte = 1 character).
          </p>
        </div>
      </div>

      <div class="message-reveal">
        <h4>🔓 Hidden Message Revealed</h4>
        {#if payloadType === 'text'}
          <div class="text-output">
            <p class="output-label">Extracted Text ({decodedPayload.length} bytes):</p>
            <pre>{decodedText}</pre>
            <div class="button-group">
              <button class="action-btn" on:click={copyToClipboard}>
                Copy to Clipboard
              </button>
              <button class="action-btn" on:click={downloadPayload}>
                Download as File
              </button>
            </div>
          </div>
        {:else}
          <div class="binary-output">
            <p class="output-label">Binary Data ({decodedPayload.length} bytes)</p>
            <p class="binary-info">This payload contains binary data that cannot be displayed as text.</p>
            <button class="action-btn" on:click={downloadPayload}>
              Download Binary File
            </button>
          </div>
        {/if}
      </div>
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

  .password-input {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    margin-top: 1rem;
  }

  .info {
    margin-top: 1rem;
    padding: 1rem;
    background: #e7f3ff;
    border-radius: 4px;
    font-size: 0.9rem;
    color: #004085;
  }

  section > .action-buttons {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 1rem;
    margin-top: 2rem;
  }

  .decode-btn {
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

  .decode-btn:hover:not(:disabled) {
    background: #333;
    transform: translateY(-2px);
  }

  .decode-btn:disabled {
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

  .output-label {
    font-size: 0.95rem;
    font-weight: 500;
    margin-bottom: 0.75rem;
    color: #0a0a0a;
  }

  pre {
    background: #f5f5f5;
    padding: 1.5rem;
    border-radius: 4px;
    overflow-x: auto;
    white-space: pre-wrap;
    word-wrap: break-word;
    font-family: 'Courier New', monospace;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .button-group {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .action-btn {
    flex: 1;
    min-width: 200px;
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

  .action-btn:hover {
    background: #333;
  }

  .binary-info {
    margin: 1rem 0 1.5rem;
    color: #666;
    font-size: 0.95rem;
  }

  .result h3 {
    color: #0a0a0a;
    margin-bottom: 2rem;
  }

  .decode-explanation {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
    color: white;
  }

  .decode-explanation h4 {
    font-size: 1.3rem;
    margin-bottom: 1rem;
    color: white;
  }

  .decode-explanation p {
    margin: 0;
    line-height: 1.7;
    font-size: 1rem;
  }

  .extraction-process {
    background: #f9f9f9;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
  }

  .extraction-process h4 {
    font-size: 1.2rem;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  .process-timeline {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .timeline-step {
    display: flex;
    gap: 1.5rem;
    align-items: flex-start;
  }

  .step-number {
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    background: #667eea;
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 1.1rem;
  }

  .step-content {
    flex: 1;
    padding-top: 0.25rem;
  }

  .step-content strong {
    display: block;
    font-size: 1rem;
    margin-bottom: 0.25rem;
    color: #0a0a0a;
  }

  .step-content p {
    margin: 0;
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
  }

  .technical-details {
    background: white;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
    border: 1px solid #e0e0e0;
  }

  .technical-details h4 {
    font-size: 1.2rem;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  .detail-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.5rem;
  }

  .detail-item {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .detail-label {
    font-size: 0.85rem;
    color: #666;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .detail-value {
    font-size: 1.3rem;
    font-weight: 600;
    color: #0a0a0a;
  }

  .lsb-extraction-demo {
    background: #f9f9f9;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
  }

  .lsb-extraction-demo h4 {
    font-size: 1.2rem;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .demo-intro {
    margin-bottom: 1.5rem;
    color: #666;
  }

  .extraction-example {
    background: white;
    padding: 2rem;
    border-radius: 4px;
  }

  .pixel-values {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 1.5rem;
  }

  .value-row {
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .channel-name {
    font-weight: 600;
    min-width: 60px;
    color: #0a0a0a;
  }

  .binary-display {
    display: flex;
    align-items: center;
    gap: 0.4rem;
  }

  .bit {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 28px;
    height: 28px;
    background: #e0e0e0;
    font-family: 'Courier New', monospace;
    font-weight: bold;
    font-size: 0.9rem;
    border-radius: 3px;
  }

  .bit.lsb {
    background: #ffeb3b;
    border: 2px solid #fbc02d;
  }

  .arrow-right {
    font-size: 1.5rem;
    color: #667eea;
    margin: 0 0.5rem;
  }

  .extracted-bit {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    background: #667eea;
    color: white;
    font-family: 'Courier New', monospace;
    font-weight: bold;
    font-size: 1.1rem;
    border-radius: 4px;
  }

  .extraction-note {
    margin: 0;
    padding: 1rem;
    background: #e7f3ff;
    border-radius: 4px;
    color: #004085;
    font-size: 0.95rem;
    line-height: 1.6;
  }

  .message-reveal {
    background: white;
    padding: 2rem;
    border-radius: 4px;
    border: 2px solid #667eea;
  }

  .message-reveal h4 {
    font-size: 1.3rem;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  @media (max-width: 768px) {
    .detail-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
