<script>
  import { onMount } from 'svelte';
  let imageFile = null;
  let imagePreview = null;
  let feedback = '';
  let results = {};
  let running = false;

  function resetAll() {
    imageFile = null;
    imagePreview = null;
    feedback = '';
    results = {};
    running = false;
  }

  function handleImageUpload(e) {
    const file = e.target.files[0];
    if (!file) return;
    if (!file.type.match('image/png')) {
      feedback = '⚠️ Please upload a PNG image';
      return;
    }
    imageFile = file;
    imagePreview = URL.createObjectURL(file);
    feedback = '';
    results = {};
  }

  async function runAnalyses() {
    if (!imageFile) {
      feedback = '⚠️ Upload an image first.';
      return;
    }
    running = true;
    feedback = '⏳ Analyzing image...';

    const img = await loadImage(imagePreview);
    const canvas = document.createElement('canvas');
    canvas.width = img.width;
    canvas.height = img.height;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(img, 0, 0);
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    const pixels = imageData.data;

    // Visual LSB plane + intensity counts
    const lsbPlane = buildLSBPlane(img.width, img.height, pixels);

    // Histogram & Chi-Square
    const { histogram, chiSquare, pairAnomalies, pairCount } = computeHistogramAndChiSquare(pixels);

    // RS Steganalysis (simplified educational version)
    const rs = computeRS(pixels, img.width, img.height);

    // Sample Pair Analysis (simple correlation measure)
    const samplePair = computeSamplePairCorrelation(pixels, img.width, img.height);

    results = {
      lsbPlaneDataUrl: lsbPlane.dataUrl,
      lsbIntensity: lsbPlane.counts,
      histogram,
      chiSquare,
      pairAnomalies,
      pairCount,
      rs,
      samplePair,
      dimensions: `${img.width}×${img.height}`
    };

    results.interpretation = interpretAnalysis(results);

    running = false;
    feedback = '✅ Analysis complete.';
  }

  function loadImage(src) {
    return new Promise(r => { const im = new Image(); im.onload = () => r(im); im.src = src; });
  }

  function buildLSBPlane(w, h, pixels) {
    const c = document.createElement('canvas');
    c.width = w; c.height = h;
    const x = c.getContext('2d');
    const out = x.createImageData(w, h);
    const counts = {0:0,85:0,170:0,255:0};
    for (let i = 0; i < pixels.length; i += 4) {
      const r = pixels[i] & 1;
      const g = pixels[i+1] & 1;
      const b = pixels[i+2] & 1;
      const intensity = (r + g + b) * 85; // 0,85,170,255
      out.data[i] = intensity;
      out.data[i+1] = intensity;
      out.data[i+2] = intensity;
      out.data[i+3] = 255;
      counts[intensity]++;
    }
    x.putImageData(out, 0, 0);
    return { dataUrl: c.toDataURL('image/png'), counts };
  }

  function computeHistogramAndChiSquare(pixels) {
    const histR = new Array(256).fill(0);
    const histG = new Array(256).fill(0);
    const histB = new Array(256).fill(0);
    for (let i = 0; i < pixels.length; i += 4) {
      histR[pixels[i]]++;
      histG[pixels[i+1]]++;
      histB[pixels[i+2]]++;
    }
    // Chi-square on even/odd pair distribution for R channel (example)
    let chiSquare = 0;
    let pairAnomalies = 0;
    let pairCount = 0;
    for (let v = 0; v < 256; v += 2) {
      const even = histR[v];
      const odd = histR[v+1];
      const total = even + odd;
      if (total === 0) continue;
      const expected = total / 2;
      chiSquare += ((even - expected) ** 2) / expected + ((odd - expected) ** 2) / expected;
      const diffRatio = Math.abs(even - odd) / (total);
      if (diffRatio < 0.05) pairAnomalies++; // near equal counts may indicate embedding
      pairCount++;
    }
    return { histogram: { r: histR, g: histG, b: histB }, chiSquare, pairAnomalies, pairCount };
  }

  function computeRS(pixels, width, height) {
    // Educational, simplified RS: evaluate groups of 4 consecutive pixels (R channel only)
    let regular = 0, singular = 0, unusable = 0;
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width - 4; x += 4) {
        const idxBase = (y * width + x) * 4;
        const orig = [];
        for (let k = 0; k < 4; k++) orig.push(pixels[idxBase + k*4]);
        const D = discrimination(orig);
        // Flip LSBs
        const flipped = orig.map(v => (v & 1) ? v - 1 : v + 1);
        const Df = discrimination(flipped);
        if (Df > D) regular++; else if (Df < D) singular++; else unusable++;
      }
    }
    const total = regular + singular + unusable;
    return { regular, singular, unusable, total };
  }

  function discrimination(arr) {
    let s = 0;
    for (let i = 0; i < arr.length - 1; i++) s += Math.abs(arr[i+1] - arr[i]);
    return s;
  }

  function computeSamplePairCorrelation(pixels, width, height) {
    let sumXY = 0, sumX = 0, sumY = 0, sumX2 = 0, sumY2 = 0, n = 0;
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width - 1; x++) {
        const idx = (y * width + x) * 4;
        const idx2 = (y * width + (x+1)) * 4;
        const a = pixels[idx]; // R channel
        const b = pixels[idx2];
        sumXY += a * b;
        sumX += a; sumY += b;
        sumX2 += a * a; sumY2 += b * b;
        n++;
      }
    }
    const numerator = (n * sumXY) - (sumX * sumY);
    const denominator = Math.sqrt((n * sumX2 - sumX**2) * (n * sumY2 - sumY**2));
    const corr = denominator === 0 ? 0 : numerator / denominator;
    return { correlation: corr };
  }

  function interpretAnalysis(r) {
    const interp = {};
    // 1. LSB Plane entropy
    const totalPix = Object.values(r.lsbIntensity).reduce((a,b)=>a+b,0) || 1;
    const probs = Object.values(r.lsbIntensity).map(c => c/totalPix);
    const entropy = -probs.reduce((s,p)=> p>0 ? s + p * Math.log2(p) : s, 0); // max 2 bits
    let lsbLevel = 'Low';
    let lsbMsg = 'LSB distribution appears structured; low randomness.';
    if (entropy > 1.4) { lsbLevel='Moderate'; lsbMsg='LSB entropy moderately high; possible light embedding.'; }
    if (entropy > 1.7) { lsbLevel='Elevated'; lsbMsg='High LSB entropy suggests randomized LSBs (possible embedding).'; }
    interp.lsbPlane = { level: lsbLevel, message: lsbMsg, entropy: entropy };

    // 2. Chi-Square normalized
    const normChi = r.chiSquare / (r.pairCount || 1); // crude normalization
    let chiLevel = 'Low';
    let chiMsg = 'Even/odd pairs show natural imbalance.';
    if (normChi < 0.35) { chiLevel='Moderate'; chiMsg='Pair balancing somewhat uniform; possible embedding.'; }
    if (normChi < 0.20) { chiLevel='Elevated'; chiMsg='Strong pair balance; likely randomized LSBs.'; }
    interp.chiSquare = { level: chiLevel, message: chiMsg, normalized: normChi };

    // 3. RS analysis closeness
    const rsTotal = r.rs.total || 1;
    const rsDiffRatio = Math.abs(r.rs.regular - r.rs.singular) / rsTotal;
    let rsLevel = 'Low';
    let rsMsg = 'Regular/Singular counts diverge normally.';
    if (rsDiffRatio < 0.08) { rsLevel='Moderate'; rsMsg='Counts approach balance; possible embedding artifacts.'; }
    if (rsDiffRatio < 0.04) { rsLevel='Elevated'; rsMsg='Regular and Singular nearly balanced; LSB randomization suspected.'; }
    interp.rs = { level: rsLevel, message: rsMsg, diffRatio: rsDiffRatio };

    // 4. Sample Pair Correlation
    const corr = r.samplePair.correlation;
    let spLevel = 'Low';
    let spMsg = 'Adjacency correlation typical for natural image.';
    if (corr < 0.55) { spLevel='Moderate'; spMsg='Correlation reduced; potential low-level embedding.'; }
    if (corr < 0.40) { spLevel='Elevated'; spMsg='Significantly reduced correlation; possible embedding.'; }
    interp.samplePair = { level: spLevel, message: spMsg, correlation: corr };

    // Aggregate simple overall (majority elevated -> elevated, any elevated -> elevated, else moderate if any moderate)
    const levels = [interp.lsbPlane.level, interp.chiSquare.level, interp.rs.level, interp.samplePair.level];
    let overall = 'Low';
    if (levels.includes('Elevated')) overall = 'Elevated'; else if (levels.includes('Moderate')) overall = 'Moderate';
    interp.overall = overall;
    return interp;
  }
</script>

<section>
  <h2>Analyze Image</h2>
  <p>Use steganalysis-inspired techniques to inspect potential hidden data patterns. Educational approximations — not forensic-grade.</p>

  <div class="card">
    <label class="label-text">PNG Image</label>
    <input type="file" accept="image/png" on:change={handleImageUpload} />
    {#if imagePreview}
      <div class="preview">
        <img src={imagePreview} alt="Uploaded" />
        <p class="meta">Dimensions: {results.dimensions || '...'} | Size: {imageFile.size.toLocaleString()} bytes</p>
      </div>
    {/if}
    <div class="action-buttons">
      <button class="analyze-btn" on:click={runAnalyses} disabled={running}>{running ? 'Analyzing...' : 'Run Analyses'}</button>
      <button class="reset-btn" on:click={resetAll}>Reset</button>
    </div>
    {#if feedback}<p class="feedback">{feedback}</p>{/if}
  </div>

  {#if results.lsbPlaneDataUrl}
  <div class="card">
    <h3>1. Visual LSB Plane</h3>
    <p>The LSB visualization shows aggregate LSB activity. Bright regions (255) indicate pixels where multiple channel LSBs are 1.</p>
    <img class="lsb-plane" src={results.lsbPlaneDataUrl} alt="LSB Plane" />
    {#if results.interpretation}
      <div class="likelihood {results.interpretation.lsbPlane.level.toLowerCase()}">Likelihood: {results.interpretation.lsbPlane.level}</div>
      <p class="heuristic">Entropy: {results.interpretation.lsbPlane.entropy.toFixed(2)} bits. {results.interpretation.lsbPlane.message}</p>
    {/if}
    <p class="note">If this plane appears overly uniform or exhibits structured noise, hidden data may be present.</p>
  </div>
  {/if}

  {#if results.histogram}
  <div class="card">
    <h3>2. Histogram & Chi-Square</h3>
    <p>Even/odd pair balancing in red channel. Near-equal pairs can indicate randomized LSB embedding.</p>
    <p class="stat-line">Chi-Square (R channel): <strong>{results.chiSquare.toFixed(2)}</strong></p>
    <p class="stat-line">Near-balanced even/odd pairs: <strong>{results.pairAnomalies}</strong> (lower distinctiveness may mean embedding)</p>
    {#if results.interpretation}
      <div class="likelihood {results.interpretation.chiSquare.level.toLowerCase()}">Likelihood: {results.interpretation.chiSquare.level}</div>
      <p class="heuristic">Normalized χ²: {results.interpretation.chiSquare.normalized.toFixed(3)}. {results.interpretation.chiSquare.message}</p>
    {/if}
    <details>
      <summary>Show raw histogram (R)</summary>
      <div class="histogram-grid">
        {#each results.histogram.r as count, value}
          {#if count > 0}
            <div class="hist-bar" style={`--h:${Math.min(100, (count / imageFile.size) * 400)}%;`} title={`Value ${value}: ${count}`}></div>
          {/if}
        {/each}
      </div>
    </details>
    <p class="note">Chi-square alone is not conclusive; patterns must be interpreted comparatively.</p>
  </div>
  {/if}

  {#if results.rs}
  <div class="card">
    <h3>3. RS Steganalysis (Simplified)</h3>
    <p>Regular vs Singular pixel groups after virtual LSB flips on R channel.</p>
    <div class="rs-grid">
      <div class="rs-item"><span class="rs-label">Regular</span><span class="rs-val">{results.rs.regular.toLocaleString()}</span></div>
      <div class="rs-item"><span class="rs-label">Singular</span><span class="rs-val">{results.rs.singular.toLocaleString()}</span></div>
      <div class="rs-item"><span class="rs-label">Unusable</span><span class="rs-val">{results.rs.unusable.toLocaleString()}</span></div>
    </div>
    {#if results.interpretation}
      <div class="likelihood {results.interpretation.rs.level.toLowerCase()}">Likelihood: {results.interpretation.rs.level}</div>
      <p class="heuristic">Diff ratio: {results.interpretation.rs.diffRatio.toFixed(3)}. {results.interpretation.rs.message}</p>
    {/if}
    <p class="note">Closer Regular/Singular counts can suggest LSB randomization. This is an educational approximation.</p>
  </div>
  {/if}

  {#if results.samplePair}
  <div class="card">
    <h3>4. Sample Pair Correlation</h3>
    <p>Measures adjacency correlation of R channel. High correlation is natural; reduced correlation may indicate embedding.</p>
    <p class="stat-line">Correlation coefficient: <strong>{results.samplePair.correlation.toFixed(4)}</strong></p>
    {#if results.interpretation}
      <div class="likelihood {results.interpretation.samplePair.level.toLowerCase()}">Likelihood: {results.interpretation.samplePair.level}</div>
      <p class="heuristic">{results.interpretation.samplePair.message}</p>
    {/if}
    <p class="note">Compare against similar clean images for meaningful interpretation.</p>
  </div>
  {/if}

  {#if results.lsbPlaneDataUrl}
  <div class="card disclaimer">
    <h4>⚠️ Disclaimer</h4>
    <p>These analyses are simplified and for learning only. Real steganalysis uses calibrated statistical baselines, multi-channel modeling, and advanced transforms.</p>
    <ul>
      <li>Results are NOT definitive evidence of hidden data.</li>
      <li>Use multiple comparative samples for reliability.</li>
      <li>Steganography detection is an evolving research field.</li>
    </ul>
  </div>
  {/if}
</section>

<style>
  h2 { font-size: 2.2rem; margin-bottom: 1rem; letter-spacing: -1px; }
  .label-text { font-size: 0.9rem; font-weight: 600; margin-bottom: 0.5rem; }
  input[type=file] { width:100%; padding:0.8rem; border:1px solid #ddd; border-radius:4px; }
  .preview { margin-top:1rem; }
  .preview img { max-width:100%; border-radius:4px; border:1px solid #e0e0e0; }
  .meta { font-size:0.75rem; color:#666; margin-top:0.5rem; }
  .card > .action-buttons { display:grid; grid-template-columns:1fr auto; gap:1rem; margin-top:1rem; }
  .analyze-btn { padding:1rem; background:#0a0a0a; color:#fff; border:none; border-radius:4px; font-size:1rem; cursor:pointer; transition: all 0.3s ease; }
  .analyze-btn:hover:not(:disabled) { background:#333; transform:translateY(-2px); }
  .analyze-btn:disabled { opacity:.5; cursor:not-allowed; }
  .reset-btn { padding:1rem 2rem; background:#f5f5f5; color:#181818; border:1px solid #ddd; border-radius:4px; font-size:1rem; font-weight:500; cursor:pointer; transition: all 0.3s ease; white-space:nowrap; }
  .reset-btn:hover { background:#e0e0e0; border-color:#ccc; transform:translateY(-2px); }
  .feedback { margin-top:1rem; background:#f5f5f5; padding:0.75rem; border-radius:4px; font-weight:500; text-align:center; }
  .card { margin-top:2rem; }
  h3 { margin-top:0; font-size:1.4rem; }
  .lsb-plane { width:100%; max-height:400px; object-fit:contain; margin-top:1rem; border:1px solid #ccc; }
  .note { font-size:0.8rem; color:#555; margin-top:0.75rem; }
  .stat-line { font-size:0.9rem; margin:0.25rem 0; }
  .histogram-grid { display:grid; grid-template-columns: repeat(auto-fill, minmax(2px,1fr)); align-items:end; gap:1px; height:120px; margin-top:1rem; }
  .hist-bar { background:#667eea; height: var(--h); }
  .rs-grid { display:grid; grid-template-columns: repeat(auto-fit,minmax(140px,1fr)); gap:1rem; margin-top:1rem; }
  .rs-item { background:#f5f5f5; padding:1rem; border-radius:4px; text-align:center; }
  .rs-label { display:block; font-size:0.75rem; text-transform:uppercase; letter-spacing:1px; color:#666; }
  .rs-val { font-size:1.2rem; font-weight:600; }
  .disclaimer { background:#fff8e1; border-left:4px solid #ff9800; }
  .disclaimer ul { margin:0.5rem 0 0 1rem; font-size:0.8rem; }
  .disclaimer li { margin-bottom:0.25rem; }
  .likelihood { display:inline-block; padding:0.35rem 0.6rem; border-radius:999px; font-size:0.7rem; font-weight:600; letter-spacing:0.5px; margin-top:0.6rem; }
  .likelihood.low { background:#e6f5e6; color:#206a20; }
  .likelihood.moderate { background:#fff4d6; color:#8a6d00; }
  .likelihood.elevated { background:#ffe3e3; color:#b30000; }
  .heuristic { font-size:0.75rem; color:#444; margin-top:0.4rem; }
</style>
