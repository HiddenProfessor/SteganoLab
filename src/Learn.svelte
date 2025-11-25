<script>
  let activeModule = 'what-is-stego';
  
  const modules = [
    { id: 'what-is-stego', title: 'What is Steganography?' },
    { id: 'how-lsb-works', title: 'How LSB Works' },
    { id: 'png-vs-jpeg', title: 'PNG vs JPEG' },
    { id: 'detection', title: 'Detection & Limitations' }
  ];
</script>

<section>
  <h2>Learn</h2>
  <p>Master the art and science of digital steganography through interactive lessons.</p>

  <div class="module-nav">
    {#each modules as module}
      <button 
        class="module-btn {activeModule === module.id ? 'active' : ''}"
        on:click={() => activeModule = module.id}
      >
        {module.title}
      </button>
    {/each}
  </div>

  {#if activeModule === 'what-is-stego'}
    <div class="module-content">
      <h3>What is Steganography?</h3>
      
      <div class="intro-card">
        <p class="lead">
          Steganography is the practice of <strong>hiding information within other information</strong>. 
          Unlike encryption which makes data unreadable, steganography makes data <em>invisible</em>.
        </p>
      </div>

      <div class="concept-card">
        <h4>Hidden in Plain Sight</h4>
        <p>
          The word "steganography" comes from Greek: <em>steganos</em> (covered) + <em>graphein</em> (writing). 
          It's been used for centuries to communicate secretly.
        </p>
        <div class="example-box">
          <strong>Historical Examples:</strong>
          <ul>
            <li><strong>Ancient Greece:</strong> Messages written on wood tablets, then covered with wax</li>
            <li><strong>World War II:</strong> Microdots containing photographs reduced to the size of a period</li>
            <li><strong>Cold War:</strong> Invisible ink and hidden messages in radio broadcasts</li>
            <li><strong>Digital Age:</strong> Data hidden in images, audio, video, and network packets</li>
          </ul>
        </div>
      </div>

      <div class="concept-card">
        <h4>Steganography vs Cryptography</h4>
        <div class="comparison-grid">
          <div class="comparison-item">
            <h5>Steganography</h5>
            <p><strong>Goal:</strong> Hide the existence of the message</p>
            <p><strong>Approach:</strong> Concealment within normal-looking data</p>
            <p><strong>Security:</strong> Through obscurity — if found, message is usually readable</p>
            <p><strong>Example:</strong> Message hidden in a cat photo</p>
          </div>
          <div class="comparison-item">
            <h5>Cryptography</h5>
            <p><strong>Goal:</strong> Make the message unreadable</p>
            <p><strong>Approach:</strong> The data is converted into an unreadable format in a predictable way.</p>
            <p><strong>Security:</strong> Through complexity — visible but encrypted</p>
            <p><strong>Example:</strong> Encrypted email using AES-256</p>
          </div>
        </div>
        <p class="note">
          💡 <strong>Best Practice:</strong> Use both! Encrypt your message first, then hide it with steganography.
        </p>
      </div>

      <div class="concept-card">
        <h4>Digital Steganography</h4>
        <p>
          Modern steganography typically hides data in digital media files because they contain 
          redundant or insignificant bits that can be modified without noticeable change, but can also be hidden in network traffic, code and other places.
        </p>        
        <div class="media-types">
          <div class="media-type">
            <span class="icon">🖼️</span>
            <strong>Images</strong>
            <p>PNG, BMP, TIFF</p>
          </div>
          <div class="media-type">
            <span class="icon">🎵</span>
            <strong>Audio</strong>
            <p>WAV, FLAC</p>
          </div>
          <div class="media-type">
            <span class="icon">🎬</span>
            <strong>Video</strong>
            <p>AVI, MP4</p>
          </div>
          <div class="media-type">
            <span class="icon">📄</span>
            <strong>Text</strong>
            <p>Whitespaces, fonts</p>
          </div>
        </div>
      </div>
    </div>
  {/if}

  {#if activeModule === 'how-lsb-works'}
    <div class="module-content">
      <h3>How LSB (Least Significant Bit) Works</h3>
      
      <div class="intro-card">
        <p class="lead">
          LSB steganography is the most common technique for hiding data in images. 
          It exploits the fact that small changes to pixel values are imperceptible to human vision.
        </p>
      </div>

      <div class="concept-card">
        <h4>Understanding Binary Numbers</h4>
        <p>Every pixel color is stored as a number from 0 to 255. In binary, this is an 8-bit value:</p>
        <div class="binary-demo">
          <div class="bit-position">
            <span class="position-label">Bit Position:</span>
            <span class="position">7</span>
            <span class="position">6</span>
            <span class="position">5</span>
            <span class="position">4</span>
            <span class="position">3</span>
            <span class="position">2</span>
            <span class="position">1</span>
            <span class="position lsb-pos">0</span>
          </div>
          <div class="bit-value">
            <span class="position-label">Bit Value:</span>
            <span class="position">128</span>
            <span class="position">64</span>
            <span class="position">32</span>
            <span class="position">16</span>
            <span class="position">8</span>
            <span class="position">4</span>
            <span class="position">2</span>
            <span class="position lsb-pos">1</span>
          </div>
          <div class="bit-value">
            <span class="position-label">Binary Value:</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit">1</span>
            <span class="bit">1</span>
            <span class="bit">0</span>
            <span class="bit lsb">1</span>
          </div>
          <div class="bit-significance">
            <span class="position-label">Significance:</span>
            <span class="sig">MSB</span>
            <span class="sig">←</span>
            <span class="sig"></span>
            <span class="sig"></span>
            <span class="sig"></span>
            <span class="sig"></span>
            <span class="sig">→</span>
            <span class="sig lsb-sig">LSB</span>
          </div>
        </div>
        <p class="explanation">
          The <strong>Least Significant Bit (LSB)</strong> is the rightmost bit. Changing it only alters the value by ±1.
         <br>
          While the <strong> Most Significant Bit (MSB)</strong>, the leftmost bit changes the value with ±128.
        </p>
      </div>

      <div class="concept-card">
        <h4>Why LSB Changes Are Invisible</h4>
        <div class="color-comparison">
          <div class="color-sample">
            <div class="color-box" style="background: rgb(237, 237, 237);"></div>
            <p><strong>Original</strong></p>
            <p>RGB: (237, 237, 237)</p>
          </div>
          <div class="arrow-between">→</div>
          <div class="color-sample">
            <div class="color-box" style="background: rgb(236, 236, 236);"></div>
            <p><strong>Modified</strong></p>
            <p>RGB: (236, 236, 236)</p>
          </div>
        </div>
        <p class="note">
          These colors are virtually identical! The human eye cannot detect a difference of 1 in a color value of 255. 
          This is a change of less than 0.4%.
        </p>
      </div>

      <div class="concept-card">
        <h4>Embedding Process</h4>
        <ol class="process-list">
          <li>
            <strong>Convert your message to binary</strong>
            <div class="code-example">
              Text: "Hi" → Binary: 01001000 01101001
            </div>
          </li>
          <li>
            <strong>Read pixel color values</strong>
            <div class="code-example">
              Pixel 1 Red: 11101101 (237)
            </div>
          </li>
          <li>
            <strong>Replace the LSB with message bit</strong>
            <div class="code-example">
              Message bit: <strong>0</strong><br>
              Original: 1110110<span class="highlight">1</span> → Modified: 1110110<span class="highlight">0</span> (236)
            </div>
          </li>
          <li>
            <strong>Repeat for all message bits</strong>
            <p>Each pixel's R, G, and B channels can hide 3 bits total.</p>
          </li>
        </ol>
      </div>

      <div class="concept-card">
        <h4>Capacity Calculation</h4>
        <div class="formula">
          <p><strong>Maximum Payload Size =</strong></p>
          <p class="math">(Image Width × Image Height × 3 channels) ÷ 8 bits per byte</p>
        </div>
        <div class="example-calc">
          <p><strong>Example:</strong> 500×500 pixel image</p>
          <p class="calc-step">500 × 500 = 250,000 pixels</p>
          <p class="calc-step">250,000 × 3 = 750,000 bits available</p>
          <p class="calc-step">750,000 ÷ 8 = <strong>93,750 bytes</strong> (~94 KB)</p>
          <p class="calc-step">This is because 1 letter, number, or symbol is "worth" 1 byte</p>

        </div>
      </div>
    </div>
  {/if}

  {#if activeModule === 'png-vs-jpeg'}
    <div class="module-content">
      <h3>Why PNG Works but JPEG Doesn't</h3>
      
      <div class="intro-card">
        <p class="lead">
          Not all image formats work the same, this makes some formats more suitable for learning steganograpy. The reason why PNG is easier than JPEG is based in understanding compression.
        </p>
      </div>

      <div class="concept-card">
        <h4>✅ PNG: Lossless Compression</h4>
        <p>
          PNG (Portable Network Graphics) uses <strong>lossless compression</strong>. Every pixel is stored exactly as you set it.
        </p>
        <div class="feature-list">
          <div class="feature">
            <span class="check">✓</span>
            <span>Pixel values remain unchanged</span>
          </div>
          <div class="feature">
            <span class="check">✓</span>
            <span>LSB modifications are preserved</span>
          </div>
          <div class="feature">
            <span class="check">✓</span>
            <span>Perfect for steganography</span>
          </div>
          <div class="feature">
            <span class="check">✓</span>
            <span>Also: BMP, TIFF, GIF</span>
          </div>
        </div>
      </div>

      <div class="concept-card">
        <h4>❌ JPEG: Lossy Compression</h4>
        <p>
          JPEG uses <strong>lossy compression</strong> based on DCT (Discrete Cosine Transform). It discards "unnecessary" data to reduce file size.
        </p>
        <div class="feature-list danger">
          <div class="feature">
            <span class="cross">✗</span>
            <span>Pixel values change during compression</span>
          </div>
          <div class="feature">
            <span class="cross">✗</span>
            <span>LSB modifications get destroyed</span>
          </div>
          <div class="feature">
            <span class="cross">✗</span>
            <span>Hidden message is corrupted or lost</span>
          </div>
          <div class="feature">
            <span class="cross">✗</span>
            <span>Not suitable for simple LSB steganography</span>
          </div>
          <p> With this said, there are still ways to use LSB steganography on JPG/JPEG files. It just has to be done
          after the DCT process and makes the LSB method more complex. </p>
        </div>
      </div>

      <div class="concept-card">
        <h4>What Happens to JPEG</h4>
        <div class="jpeg-process">
          <div class="step">
            <strong>1. Block Division</strong>
            <p>Image divided into 8×8 pixel blocks</p>
          </div>
          <div class="step">
            <strong>2. DCT Transform</strong>
            <p>Converts spatial data to frequency data</p>
          </div>
          <div class="step">
            <strong>3. Quantization</strong>
            <p>High-frequency data discarded (this destroys LSB)</p>
          </div>
          <div class="step">
            <strong>4. Encoding</strong>
            <p>Compressed data stored with approximations</p>
          </div>
        </div>
        <p class="warning">
          ⚠️ Even at 100% quality, JPEG still applies lossy compression that can corrupt hidden data.
        </p>
      </div>

      <div class="concept-card">
        <h4>Format Comparison</h4>
        <table class="comparison-table">
          <thead>
            <tr>
              <th>Feature</th>
              <th>PNG</th>
              <th>JPEG</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Compression</td>
              <td class="good">Lossless</td>
              <td class="bad">Lossy</td>
            </tr>
            <tr>
              <td>Pixel Accuracy</td>
              <td class="good">Perfect</td>
              <td class="bad">Approximate</td>
            </tr>
            <tr>
              <td>LSB Steganography</td>
              <td class="good">✓ Easy</td>
              <td class="bad">✗ Complex</td>
            </tr>
            <tr>
              <td>File Size</td>
              <td class="neutral">Larger</td>
              <td class="good">Smaller</td>
            </tr>
            <tr>
              <td>Best For</td>
              <td class="neutral">Graphics, text</td>
              <td class="neutral">Photos</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  {/if}

  {#if activeModule === 'detection'}
    <div class="module-content">
      <h3>Detection & Limitations</h3>
      
      <div class="intro-card">
        <p class="lead">
          LSB steganography is <strong>not cryptographically secure</strong>. It can be detected and broken with proper analysis.
        </p>
      </div>

      <div class="concept-card warning-card">
        <h4>⚠️ Important Disclaimer</h4>
        <p>
          <strong>Simple LSB steganography should only be used for educational purposes.</strong> 
          It is absolutely not recommended to use this website for hiding sensitive or covert data because:
        </p>
        <ul>
          <li>It can quite easily be detected with steganalysis tools and statistical analysis</li>
          <li>Password mode doesn't encrypt—it only randomizes positions</li>
          <li>The technique is well-known and widely documented</li>
        </ul>
      </div>

      <div class="concept-card">
        <h4>Detection Methods (Steganalysis)</h4>
        
        <div class="detection-method">
          <h5>1. Visual Inspection</h5>
          <p>
            Extracting and viewing LSB planes can reveal patterns. If the LSB plane looks random or contains visible structure, data may be hidden.
          </p>
        </div>

        <div class="detection-method">
          <h5>2. Statistical Analysis</h5>
          <p>
            <strong>Chi-Square Test:</strong> Analyzes the distribution of color values. Embedded data creates statistical anomalies.
          </p>
          <p>
            <strong>Histogram Analysis:</strong> Natural images have smooth histograms. LSB embedding creates "pairs" of values that appear more frequently.
          </p>
        </div>

        <div class="detection-method">
          <h5>3. RS Steganalysis</h5>
          <p>
            Regular/Singular (RS) analysis detects non-random modifications to LSBs by examining pixel group properties.
          </p>
        </div>

        <div class="detection-method">
          <h5>4. Sample Pair Analysis</h5>
          <p>
            Compares adjacent pixels to detect correlations broken by LSB embedding.
          </p>
        </div>
      </div>

      <div class="concept-card">
        <h4>Limitations</h4>
        <div class="limitation-grid">
          <div class="limitation">
            <h5>Not Encryption</h5>
            <p>Once detected, the message is readable in plain text (unless you encrypted it first...obviously)</p>
          </div>
          <div class="limitation">
            <h5>Format Dependent</h5>
            <p>The format of the file changes the complexity of using LSB or steganographic methods. Nothing is impossible, but some things are unnecessarily complex</p>
          </div>
          <div class="limitation">
            <h5>Capacity Limited</h5>
            <p>Can only hide small amounts of data relative to image size</p>
          </div>
          <div class="limitation">
            <h5>Detectability</h5>
            <p>Sophisticated tools can identify LSB steganography with high accuracy</p>
          </div>
          <div class="limitation">
            <h5>Fragility</h5>
            <p>Any image modification (crop, resize, filter) can corrupt the hidden message</p>
          </div>
          <div class="limitation">
            <h5>Password Weakness</h5>
            <p>Password-based embedding randomizes positions but doesn't protect content</p>
          </div>
        </div>
      </div>

      <div class="concept-card">
        <h4>Best Practices</h4>
        <ol class="best-practices">
          <li><strong>Encrypt first:</strong> Use AES or similar before embedding</li>
          <li><strong>Use sparingly:</strong> Don't fill entire capacity—leave some pixels unmodified</li>
          <li><strong>Choose wisely:</strong> Use images with lots of detail and noise</li>
          <li><strong>Avoid patterns:</strong> Random embedding is better than sequential</li>
          <li><strong>Test extraction:</strong> Always verify your message can be recovered</li>
          <li><strong>Educate yourself:</strong> Understand the limitations before relying on steganography</li>
        </ol>
      </div>

      <div class="concept-card ethics-card">
        <h4>Educational Use Only</h4>
        <p>
          This tool is designed for learning about digital steganography, image processing, and information security. 
          Use it to understand how data hiding works, explore its capabilities and limitations, and appreciate 
          the fascinating intersection of steganography and visual perception.
        </p>
        <p>
          <strong>Remember:</strong> Real security requires proper encryption, secure key exchange, and understanding 
          of cryptographic principles. Steganography alone is not sufficient for protecting sensitive information.
        </p>
      </div>
    </div>
  {/if}
</section>

<style>
  .module-nav {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin-bottom: 2rem;
  }

  .module-btn {
    padding: 1rem;
    background: white;
    border: 2px solid #e0e0e0;
    border-radius: 4px;
    font-size: 1rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    color: #0a0a0a;
  }

  .module-btn:hover {
    border-color: #667eea;
    transform: translateY(-2px);
  }

  .module-btn.active {
    background: #667eea;
    border-color: #667eea;
    color: white;
  }

  .module-content {
    animation: fadeIn 0.5s ease-out;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .module-content h3 {
    font-size: 2rem;
    font-weight: 500;
    margin-bottom: 1.5rem;
    color: #0a0a0a;
  }

  .intro-card {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
    color: white;
  }

  .lead {
    font-size: 1.25rem;
    line-height: 1.7;
    margin: 0;
    color: white;
  }

  .concept-card {
    background: white;
    padding: 2rem;
    border-radius: 4px;
    margin-bottom: 2rem;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  }

  .concept-card h4 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
    color: #0a0a0a;
  }

  .concept-card h5 {
    font-size: 1.2rem;
    margin-bottom: 0.75rem;
    color: #0a0a0a;
  }

  .concept-card p {
    line-height: 1.7;
    color: #333;
    margin-bottom: 1rem;
  }

  .example-box {
    background: #f9f9f9;
    padding: 1.5rem;
    border-radius: 4px;
    margin-top: 1rem;
  }

  .example-box ul {
    margin: 0.5rem 0 0 0;
    padding-left: 1.5rem;
  }

  .example-box li {
    margin-bottom: 0.75rem;
    line-height: 1.6;
  }

  .comparison-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 1.5rem;
  }

  .comparison-item {
    padding: 1.5rem;
    background: #f9f9f9;
    border-radius: 4px;
  }

  .comparison-item h5 {
    margin-bottom: 1rem;
    color: #667eea;
  }

  .comparison-item p {
    margin-bottom: 0.75rem;
    font-size: 0.95rem;
  }

  .note {
    background: #e7f3ff;
    padding: 1rem;
    border-radius: 4px;
    border-left: 4px solid #667eea;
    margin-top: 1.5rem;
    color: #004085;
  }

  .media-types {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .media-type {
    text-align: center;
    padding: 1.5rem;
    background: #f9f9f9;
    border-radius: 4px;
  }

  .media-type .icon {
    font-size: 2.5rem;
    display: block;
    margin-bottom: 0.5rem;
  }

  .media-type strong {
    display: block;
    margin-bottom: 0.25rem;
    color: #0a0a0a;
  }

  .media-type p {
    margin: 0;
    font-size: 0.9rem;
    color: #666;
  }

  .binary-demo {
    background: #f5f5f5;
    padding: 2rem;
    border-radius: 4px;
    margin: 1.5rem 0;
  }

  .bit-position, .bit-value, .bit-significance {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1rem;
  }

  .position-label {
    min-width: 120px;
    font-weight: 600;
    font-size: 0.9rem;
    color: #0a0a0a;
  }

  .position, .bit, .sig {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: #e0e0e0;
    font-family: 'Courier New', monospace;
    font-weight: bold;
    border-radius: 4px;
  }

  .lsb-pos, .lsb, .lsb-sig {
    background: #ffeb3b;
    border: 2px solid #fbc02d;
  }

  .explanation {
    margin-top: 1rem;
    color: #333;
  }

  .color-comparison {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 2rem;
    margin: 2rem 0;
  }

  .color-sample {
    text-align: center;
  }

  .color-box {
    width: 150px;
    height: 150px;
    border-radius: 4px;
    border: 2px solid #ccc;
    margin-bottom: 1rem;
  }

  .arrow-between {
    font-size: 2rem;
    color: #667eea;
  }

  .process-list {
    counter-reset: item;
    list-style: none;
    padding: 0;
  }

  .process-list li {
    counter-increment: item;
    margin-bottom: 2rem;
    padding-left: 3rem;
    position: relative;
  }

  .process-list li::before {
    content: counter(item);
    position: absolute;
    left: 0;
    top: 0;
    width: 35px;
    height: 35px;
    background: #667eea;
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
  }

  .code-example {
    background: #1e1e1e;
    color: #d4d4d4;
    padding: 1rem;
    border-radius: 4px;
    font-family: 'Courier New', monospace;
    margin-top: 0.75rem;
    font-size: 0.95rem;
    line-height: 1.6;
  }

  .highlight {
    background: #ffeb3b;
    color: #000;
    padding: 0 4px;
    border-radius: 2px;
  }

  .formula {
    background: #f9f9f9;
    padding: 1.5rem;
    border-radius: 4px;
    text-align: center;
    margin: 1.5rem 0;
  }

  .math {
    font-size: 1.1rem;
    font-family: 'Courier New', monospace;
    color: #667eea;
    font-weight: bold;
  }

  .example-calc {
    background: #e7f3ff;
    padding: 1.5rem;
    border-radius: 4px;
  }

  .calc-step {
    font-family: 'Courier New', monospace;
    margin-bottom: 0.5rem;
  }

  .feature-list {
    margin-top: 1.5rem;
  }

  .feature {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 0.75rem;
    margin-bottom: 0.5rem;
    background: #f9f9f9;
    border-radius: 4px;
  }

  .check {
    color: #4caf50;
    font-size: 1.5rem;
    font-weight: bold;
  }

  .cross {
    color: #f44336;
    font-size: 1.5rem;
    font-weight: bold;
  }

  .jpeg-process {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0;
  }

  .step {
    padding: 1.5rem;
    background: #f9f9f9;
    border-radius: 4px;
    text-align: center;
  }

  .step strong {
    display: block;
    margin-bottom: 0.5rem;
    color: #667eea;
  }

  .warning {
    background: #fff3cd;
    padding: 1rem;
    border-radius: 4px;
    color: #856404;
    margin-top: 1.5rem;
  }

  .comparison-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 1.5rem;
  }

  .comparison-table th,
  .comparison-table td {
    padding: 1rem;
    text-align: left;
    border-bottom: 1px solid #e0e0e0;
  }

  .comparison-table th {
    background: #f9f9f9;
    font-weight: 600;
  }

  .good {
    color: #4caf50;
    font-weight: 600;
  }

  .bad {
    color: #f44336;
    font-weight: 600;
  }

  .neutral {
    color: #666;
  }

  .warning-card {
    border-left: 4px solid #ff9800;
    background: #fff8e1;
  }

  .detection-method {
    margin-bottom: 2rem;
    padding: 1.5rem;
    background: #f9f9f9;
    border-radius: 4px;
  }

  .limitation-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
    margin-top: 1.5rem;
  }

  .limitation {
    padding: 1.5rem;
    background: #f9f9f9;
    border-radius: 4px;
    border-left: 4px solid #f44336;
  }

  .limitation h5 {
    color: #f44336;
    margin-bottom: 0.5rem;
  }

  .best-practices {
    counter-reset: practice;
    list-style: none;
    padding: 0;
  }

  .best-practices li {
    counter-increment: practice;
    padding-left: 3rem;
    margin-bottom: 1.5rem;
    position: relative;
    line-height: 1.7;
  }

  .best-practices li::before {
    content: counter(practice);
    position: absolute;
    left: 0;
    top: 0;
    width: 35px;
    height: 35px;
    background: #4caf50;
    color: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
  }

  .ethics-card {
    border-left: 4px solid #667eea;
    background: #f0f4ff;
  }

  @media (max-width: 768px) {
    .comparison-grid {
      grid-template-columns: 1fr;
    }

    .module-nav {
      grid-template-columns: 1fr;
    }
  }
</style>
