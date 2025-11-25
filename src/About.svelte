<script>
  // About page currently static; reserved for future dynamic additions.
</script>

<section class="about">
  <h2 style="color:#0057b8;">About the Creator</h2>
  <p class="lead" style="color:#222;">This project was developed as part of ongoing research and teaching in cybersecurity at the University of Borås and is being published under the <strong>Hidden Professor</strong> pseudonym. As educators, we have a responsibility to translate complex security concepts into practical knowledge that people can actually use.</p>

  <p style="color:#222;">The challenge with cybersecurity education is making it relevant without being alarmist, and actionable without being overwhelming. People encounter technology continuously—yet often without the mental models needed to evaluate risk. PNG steganography, message integrity, and statistical detection form an approachable gateway into deeper security thinking.</p>

  <p style="color:#222;">Steganography presents a unique teaching opportunity because images and media are encountered constantly, yet few people consider that ordinary files may carry hidden information or data. It sits at the intersection of perception, data representation, and trust—an ideal lens for illustrating how benign content can silently embed additional information.</p>

  <p style="color:#222;">This tool emerged from classroom discussions about the persistent gap between security best practices and real-world behavior. Students often have trouble with keeping encryption and steganography separated. This project is part of that answer: showing not just how hiding works, but how detection, skepticism, and verification work in practice.</p>

  <div class="values-grid">
    <div class="value" style="background:#f5f8fa;border:1px solid #dbeafe;">
      <h3 style="color:#0057b8;">Pedagogy First</h3>
      <p style="color:#222;">Concepts are surfaced progressively — visual first, then structural, then statistical — to build layered understanding.</p>
    </div>
    <div class="value" style="background:#f5f8fa;border:1px solid #dbeafe;">
      <h3 style="color:#0057b8;">Transparency</h3>
      <p style="color:#222;">No obfuscation of logic: algorithms, heuristics, and limitations are explicitly described to encourage inspection and critique.</p>
    </div>
    <div class="value" style="background:#f5f8fa;border:1px solid #dbeafe;">
      <h3 style="color:#0057b8;">Ethics & Boundaries</h3>
      <p style="color:#222;">Steganography is dual-use. Here it is framed strictly as a defensive and educational subject—never for concealment of harmful activity.</p>
    </div>
    <div class="value" style="background:#f5f8fa;border:1px solid #dbeafe;">
      <h3 style="color:#0057b8;">Pragmatism</h3>
      <p style="color:#222;">Instead of abstract warnings, the interface demonstrates concrete signals and analytical friction users face when validating media.</p>
    </div>
  </div>

  <div class="disclaimer" style="background:#fff8e1;border-left:4px solid #ff9800;">
    <h4 style="color:#b30000;">Educational Scope</h4>
    <p style="color:#222;">This platform is intentionally <strong>not a forensic or production security tool</strong>. It simplifies methods (e.g., steganalysis thresholds, PRNG seeding) to keep cognitive load low while still conveying authentic patterns. For rigorous incident analysis, specialized tooling and controlled baselines are required.</p>
    <ul>
      <li style="color:#222;">No guarantees of detection accuracy—heuristics are illustrative only.</li>
      <li style="color:#222;">Not designed for covert communication; payload features are restricted.</li>
      <li style="color:#222;">Encourages comparative reasoning, not binary “safe/unsafe” judgments.</li>
    </ul>
  </div>

  <section class="why-png">
    <h3 style="color:#0057b8;">Why PNG?</h3>
    <p class="intro" style="color:#222;">PNG is used here deliberately—its structural properties make it ideal for teaching least significant bit concepts without introducing compression artifacts or unpredictable transformations.</p>
    <ul class="png-points">
      <li style="color:#222;"><strong>Lossless storage:</strong> Pixel values survive round trips, so LSB manipulations remain intact for demonstration.</li>
      <li style="color:#222;"><strong>Deterministic decoding:</strong> No quantization stages (unlike JPEG) that would erase or smear low-bit changes.</li>
      <li style="color:#222;"><strong>Alpha channel flexibility:</strong> Optional transparency channel enables discussion of multi-channel embedding choices.</li>
      <li style="color:#222;"><strong>Broad ecosystem support:</strong> Universally viewable in browsers—low friction for learners.</li>
      <li style="color:#222;"><strong>Didactic clarity:</strong> Students can directly map a modified bit to a visible/non-visible effect without compression noise.</li>
    </ul>
    <p class="note-minor" style="color:#444;">Other formats (JPEG, WebP, AVIF) introduce lossy stages making introductory LSB reasoning harder; they are valuable for advanced topics but not first exposure.</p>
  </section>

  <section class="references">
    <h3 style="color:#0057b8;">Selected References</h3>
    <p class="intro" style="color:#222;">Key works and resources that shaped the educational framing of this project:</p>
    <ul class="ref-list">
      <li style="color:#222;">Jessica Fridrich, Miroslav Goljan, Rui Du. <em>Detecting LSB Steganography in Color and Gray-scale Images</em>. IEEE Multimedia, 2001.</li>
      <li style="color:#222;">Andreas Westfeld, Andreas Pfitzmann. <em>Attacks on Steganographic Systems</em>. Information Hiding Workshop (IH 2000).</li>
      <li style="color:#222;">Neil F. Johnson, Sushil Jajodia. <em>Exploring Steganography: Seeing the Unseen</em>. IEEE Computer, 1998.</li>
      <li style="color:#222;">Niels Provos, Peter Honeyman. <em>Detecting Steganographic Content on the Internet</em>. CITI Tech Report, 2001.</li>
      <li style="color:#222;">Tayana Morkel, Jan H. P. Eloff, Martin S. Olivier. <em>An Overview of Image Steganography</em>. ISSA Conference, 2005.</li>
    </ul>
    <p class="note-minor" style="color:#444;">These citations are provided for study; consult original publications for rigorous detail beyond the simplified implementations shown here.</p>
  </section>
</section>

<style>
  .about { max-width: 880px; }
  h2 { font-size: 2.4rem; letter-spacing: -1px; margin-bottom: 1.2rem; }
  .lead { font-size: 1.05rem; line-height: 1.55; margin-bottom: 1.2rem; }
  .about p { line-height: 1.55; font-size: 0.95rem; margin: 0 0 1.05rem; }
  .values-grid { display: grid; gap: 1.2rem; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); margin: 2rem 0; }
  .value { background: #f8f9fa; padding: 1.1rem 1rem 1rem; border-radius: 6px; border: 1px solid #eceeef; }
  .value h3 { margin: 0 0 .4rem; font-size: 0.9rem; text-transform: uppercase; letter-spacing: 1px; color: #444; }
  .value p { margin: 0; font-size: 0.8rem; line-height: 1.4; color: #333; }
  .disclaimer { background: #fff8e1; border-left: 4px solid #ff9800; padding: 1rem 1.1rem; border-radius: 4px; margin: 2.2rem 0 1.4rem; }
  .disclaimer h4 { margin: 0 0 .6rem; font-size: 1rem; }
  .disclaimer ul { margin: 0.4rem 0 0 1.1rem; padding: 0; font-size: 0.8rem; }
  .disclaimer li { margin-bottom: 0.35rem; }
  .closing { font-style: italic; font-size: 0.9rem; margin-top: 1.6rem; color: #222; }
  em { font-style: italic; }
  .why-png, .references { margin: 2.4rem 0 1.8rem; }
  .why-png h3, .references h3 { margin: 0 0 .8rem; font-size: 1.3rem; letter-spacing: -0.5px; }
  .png-points, .ref-list { margin: .4rem 0 1rem 1.2rem; padding: 0; font-size: 0.85rem; line-height: 1.4; }
  .png-points li { margin-bottom: .45rem; }
  .ref-list li { margin-bottom: .5rem; }
  .note-minor { font-size: 0.7rem; color:#555; margin-top:.4rem; }
</style>
