<script>
  import { onMount } from 'svelte';
  
  export let originalImage = null;
  export let encodedImage = null;
  export let visible = false;
  let canvas;
  let ctx;
  let selectedPixel = { x: 0, y: 0 };
  let originalPixelData = null;
  let encodedPixelData = null;
  let zoom = 10;
  let totalModified = 0;
  let totalPixels = 0;
  let originalLSBPlane = null;
  let encodedLSBPlane = null;

  onMount(() => {
    if (canvas) {
      ctx = canvas.getContext('2d');
    }
  });

  async function analyzePixels() {
    if (!originalImage || !encodedImage || !ctx) return;

    const original = await loadImage(originalImage);
    const encoded = await loadImage(encodedImage);

    // Draw small section around selected pixel
    const startX = Math.max(0, selectedPixel.x - 5);
    const startY = Math.max(0, selectedPixel.y - 5);
    
    canvas.width = 11 * zoom;
    canvas.height = 11 * zoom;

    // Get pixel data
    const origCanvas = document.createElement('canvas');
    origCanvas.width = original.width;
    origCanvas.height = original.height;
    const origCtx = origCanvas.getContext('2d');
    origCtx.drawImage(original, 0, 0);

    const encCanvas = document.createElement('canvas');
    encCanvas.width = encoded.width;
    encCanvas.height = encoded.height;
    const encCtx = encCanvas.getContext('2d');
    encCtx.drawImage(encoded, 0, 0);

    // Calculate total modifications across entire image
    totalModified = 0;
    totalPixels = encoded.width * encoded.height;
    
    for (let py = 0; py < encoded.height; py++) {
      for (let px = 0; px < encoded.width; px++) {
        const origData = origCtx.getImageData(px, py, 1, 1).data;
        const encData = encCtx.getImageData(px, py, 1, 1).data;

        if ((origData[0] & 1) !== (encData[0] & 1) ||
            (origData[1] & 1) !== (encData[1] & 1) ||
            (origData[2] & 1) !== (encData[2] & 1)) {
          totalModified++;
        }
      }
    }

    // Draw grid
    for (let y = 0; y < 11; y++) {
      for (let x = 0; x < 11; x++) {
        const px = startX + x;
        const py = startY + y;

        if (px < encoded.width && py < encoded.height) {
          const origData = origCtx.getImageData(px, py, 1, 1).data;
          const encData = encCtx.getImageData(px, py, 1, 1).data;

          // Draw pixel color
          ctx.fillStyle = `rgb(${encData[0]}, ${encData[1]}, ${encData[2]})`;
          ctx.fillRect(x * zoom, y * zoom, zoom, zoom);
          
          // Draw grid lines
          ctx.strokeStyle = '#333';
          ctx.lineWidth = 1;
          ctx.strokeRect(x * zoom, y * zoom, zoom, zoom);
        }
      }
    }

    // Get selected pixel details
    const centerX = selectedPixel.x;
    const centerY = selectedPixel.y;
    
    if (centerX < original.width && centerY < original.height) {
      const origData = origCtx.getImageData(centerX, centerY, 1, 1).data;
      const encData = encCtx.getImageData(centerX, centerY, 1, 1).data;

      originalPixelData = {
        r: origData[0],
        g: origData[1],
        b: origData[2],
        rBinary: origData[0].toString(2).padStart(8, '0'),
        gBinary: origData[1].toString(2).padStart(8, '0'),
        bBinary: origData[2].toString(2).padStart(8, '0')
      };

      encodedPixelData = {
        r: encData[0],
        g: encData[1],
        b: encData[2],
        rBinary: encData[0].toString(2).padStart(8, '0'),
        gBinary: encData[1].toString(2).padStart(8, '0'),
        bBinary: encData[2].toString(2).padStart(8, '0')
      };
    }
  }

  function loadImage(src) {
    return new Promise((resolve) => {
      const img = new Image();
      img.onload = () => resolve(img);
      img.src = src;
    });
  }

  async function generateLSBPlanes() {
    if (!originalImage || !encodedImage) return;

    const original = await loadImage(originalImage);
    const encoded = await loadImage(encodedImage);

    // Generate original LSB plane
    const origCanvas = document.createElement('canvas');
    origCanvas.width = original.width;
    origCanvas.height = original.height;
    const origCtx = origCanvas.getContext('2d');
    origCtx.drawImage(original, 0, 0);
    const origData = origCtx.getImageData(0, 0, original.width, original.height).data;
    originalLSBPlane = buildLSBPlane(original.width, original.height, origData);

    // Generate encoded LSB plane
    const encCanvas = document.createElement('canvas');
    encCanvas.width = encoded.width;
    encCanvas.height = encoded.height;
    const encCtx = encCanvas.getContext('2d');
    encCtx.drawImage(encoded, 0, 0);
    const encData = encCtx.getImageData(0, 0, encoded.width, encoded.height).data;
    encodedLSBPlane = buildLSBPlane(encoded.width, encoded.height, encData);
  }

  function buildLSBPlane(width, height, pixels) {
    const canvas = document.createElement('canvas');
    canvas.width = width;
    canvas.height = height;
    const ctx = canvas.getContext('2d');
    const imageData = ctx.createImageData(width, height);
    
    for (let i = 0; i < pixels.length; i += 4) {
      const r = pixels[i] & 1;
      const g = pixels[i + 1] & 1;
      const b = pixels[i + 2] & 1;
      const intensity = (r + g + b) * 85; // 0, 85, 170, or 255
      
      imageData.data[i] = intensity;
      imageData.data[i + 1] = intensity;
      imageData.data[i + 2] = intensity;
      imageData.data[i + 3] = 255; // Alpha
    }
    
    ctx.putImageData(imageData, 0, 0);
    return canvas.toDataURL('image/png');
  }

  $: if (visible && originalImage && encodedImage) {
    analyzePixels();
    generateLSBPlanes();
  }
</script>

{#if visible}
<div class="visualizer-container">
  <div class="visualizer">
    <h3>Pixel-Level Analysis</h3>
    
    <div class="explanation-section">
      <h4>What Just Happened?</h4>
      <p>
        Your message was hidden inside the image using <strong>LSB (Least Significant Bit) steganography</strong>. 
        This technique modifies the smallest bit of each color channel in selected pixels—changes so subtle they're 
        invisible to the human eye, but sufficient to encode your entire message.
      </p>
    </div>

    <div class="lsb-explainer">
      <h4>Understanding LSB (Least Significant Bit)</h4>
      <p class="explainer-intro">
        Each pixel in your image has RGB color values (0-255). In binary, these are 8-bit numbers. 
        The rightmost bit is the "least significant"—changing it only alters the color value by ±1.
      </p>
      
      <div class="binary-example">
        <div class="binary-row">
          <span class="label">Original Red value:</span>
          <div class="binary-display">
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit lsb">1</span>
            <span class="decimal">= 237</span>
          </div>
        </div>
        <div class="arrow">↓ Change LSB to hide a '0' bit</div>
        <div class="binary-row">
          <span class="label">Modified Red value:</span>
          <div class="binary-display">
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit lsb modified">0</span>
            <span class="decimal">= 236</span>
          </div>
        </div>
      </div>

      <p class="impact">
        <strong>Visual Impact:</strong> 237 → 236 is a change of less than 0.4%. 
        The human eye cannot detect such minute color differences, making your message effectively invisible.
      </p>
    </div>

    <div class="process-explainer">
      <h4>How Your Message Was Embedded</h4>
      <ol class="process-steps">
        <li>
          <strong>Message Conversion:</strong> Your text was converted into binary (1s and 0s)
        </li>
        <li>
          <strong>Position Selection:</strong> {#if originalImage}Sequential embedding from pixel (0,0) onwards{:else}Embedding positions determined{/if}
        </li>
        <li>
          <strong>LSB Modification:</strong> Each bit of your message replaced the LSB of RGB channels
        </li>
        <li>
          <strong>Length Header:</strong> A 32-bit header was added first, storing the message length for extraction
        </li>
      </ol>
    </div>
 {#if visible && originalLSBPlane && encodedLSBPlane}
        <div class="lsb-planes-section">
          <h3>LSB Plane Visualization</h3>
          <p class="lsb-explanation">
            These images show only the <strong>least significant bits</strong> from each color channel. 
            Bright pixels indicate where LSBs are set to 1. Notice how the encoded image's LSB plane 
            contains visible patterns where your hidden data was embedded.
          </p>
          
          <div class="lsb-comparison">
            <div class="lsb-item">
              <p class="lsb-label">Original LSB Plane</p>
              <img src={originalLSBPlane} alt="Original LSB Plane" />
              <p class="lsb-note">Natural randomness from image content</p>
            </div>
            <div class="lsb-item">
              <p class="lsb-label">Encoded LSB Plane</p>
              <img src={encodedLSBPlane} alt="Encoded LSB Plane" />
              <p class="lsb-note">Contains hidden message patterns</p>
            </div>
          </div>

          <div class="lsb-info-box">
            <p>💡 <strong>What you're seeing:</strong> Each pixel's brightness represents the sum of R, G, and B least significant bits (0-3 bits set, mapped to 0, 85, 170, or 255). The encoded version shows where data was embedded—sequential embedding creates visible patterns starting from the top-left, while password-based embedding appears more random.</p>
          </div>
        </div>
      {/if}
    </div>
</div>
{/if}

<style>
  .visualizer-container {
    margin-top: 2rem;
  }

  .visualizer {
    margin-top: 2rem;
    padding: 2rem;
    background: #f9f9f9;
    border-radius: 4px;
    border: 1px solid #e0e0e0;
  }

  h3 {
    font-size: 1.5rem;
    font-weight: 500;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  h4 {
    font-size: 1.2rem;
    font-weight: 500;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .description {
    font-size: 0.95rem;
    color: #666;
    margin-bottom: 1.5rem;
  }

  .explanation-section {
    background: white;
    padding: 1.5rem;
    border-radius: 4px;
    margin-bottom: 2rem;
    border-left: 4px solid #667eea;
  }

  .explanation-section p {
    margin: 0;
    line-height: 1.7;
    color: #333;
  }

  .lsb-explainer {
    background: white;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
  }

  .explainer-intro {
    margin-bottom: 1.5rem;
    color: #666;
    line-height: 1.7;
  }

  .binary-example {
    background: #f5f5f5;
    padding: 2rem;
    border-radius: 4px;
    margin: 1.5rem 0;
  }

  .binary-row {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .label {
    font-size: 0.9rem;
    font-weight: 500;
    min-width: 150px;
    color: #0a0a0a;
  }

  .binary-display {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .bit {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 32px;
    height: 32px;
    background: #e0e0e0;
    font-family: 'Courier New', monospace;
    font-weight: bold;
    font-size: 1rem;
    border-radius: 4px;
  }

  .bit.lsb {
    background: #ffeb3b;
    border: 2px solid #fbc02d;
  }

  .bit.modified {
    background: #ff00ff;
    color: white;
    animation: pulse 1s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
  }

  .decimal {
    font-family: 'Courier New', monospace;
    font-weight: bold;
    margin-left: 0.5rem;
    color: #0a0a0a;
  }

  .arrow {
    text-align: center;
    font-size: 1.5rem;
    color: #667eea;
    margin: 1rem 0;
    font-weight: bold;
  }

  .impact {
    margin-top: 1.5rem;
    padding: 1rem;
    background: #e7f3ff;
    border-radius: 4px;
    color: #004085;
    line-height: 1.7;
  }

  .process-explainer {
    background: white;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
  }

  .process-steps {
    list-style: none;
    padding: 0;
    counter-reset: step-counter;
  }

  .process-steps li {
    position: relative;
    padding-left: 3rem;
    margin-bottom: 1.5rem;
    line-height: 1.7;
    color: #333;
  }

  .process-steps li::before {
    content: counter(step-counter);
    counter-increment: step-counter;
    position: absolute;
    left: 0;
    top: 0;
    width: 32px;
    height: 32px;
    background: #667eea;
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 0.9rem;
  }

  .process-steps strong {
    color: #0a0a0a;
  }

  .statistics {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-bottom: 2rem;
    padding: 1.5rem;
    background: white;
    border-radius: 4px;
    border: 1px solid #e0e0e0;
  }

  .stat-item {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .stat-label {
    font-size: 0.85rem;
    color: #666;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .stat-value {
    font-size: 1.5rem;
    font-weight: 600;
    color: #0a0a0a;
  }

  .canvas-container {
    text-align: center;
    margin-bottom: 2rem;
  }

  canvas {
    border: 2px solid #333;
    border-radius: 4px;
    image-rendering: pixelated;
  }

  .canvas-note {
    margin-top: 0.5rem;
    font-size: 0.85rem;
    color: #666;
  }

  .pixel-detail {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-bottom: 1.5rem;
  }

  .detail-column h4 {
    font-size: 1.1rem;
    font-weight: 500;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .color-value {
    margin-bottom: 0.75rem;
    font-family: 'Courier New', monospace;
    font-size: 0.95rem;
  }

  .channel {
    display: inline-block;
    width: 25px;
    font-weight: bold;
    color: #0a0a0a;
  }

  .binary {
    margin-left: 1rem;
    color: #666;
  }

  .highlight-lsb {
    position: relative;
  }

  .highlight-lsb::after {
    content: '';
    position: absolute;
    bottom: -2px;
    right: 0;
    width: 12px;
    height: 2px;
    background: #ff00ff;
  }

  .explanation {
    padding: 1rem;
    background: #e7f3ff;
    border-radius: 4px;
    border-left: 4px solid #667eea;
  }

  .explanation p {
    margin: 0;
    font-size: 0.95rem;
    color: #004085;
  }

  .lsb-planes-section {
    margin-top: 3rem;
    padding-top: 2rem;
    border-top: 2px solid #e0e0e0;
  }

  .lsb-planes-section h3 {
    font-size: 1.5rem;
    font-weight: 500;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .lsb-explanation {
    font-size: 1rem;
    line-height: 1.6;
    color: #333;
    margin-bottom: 2rem;
  }

  .lsb-comparison {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-bottom: 2rem;
  }

  .lsb-item {
    text-align: center;
  }

  .lsb-label {
    font-size: 0.95rem;
    font-weight: 600;
    margin-bottom: 1rem;
    color: #0057b8;
  }

  .lsb-item img {
    max-width: 100%;
    border-radius: 4px;
    border: 1px solid #e0e0e0;
    background: #f5f5f5;
  }

  .lsb-note {
    font-size: 0.85rem;
    color: #666;
    margin-top: 0.75rem;
    font-style: italic;
  }

  .lsb-info-box {
    padding: 1.25rem;
    background: #e3f0ff;
    border-left: 4px solid #0057b8;
    border-radius: 4px;
  }

  .lsb-info-box p {
    margin: 0;
    font-size: 0.9rem;
    line-height: 1.6;
    color: #222;
  }

  @media (max-width: 768px) {
    .pixel-detail {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    .lsb-comparison {
      grid-template-columns: 1fr;
    }
  }
</style>
