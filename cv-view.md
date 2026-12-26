
---
layout: default
title: Curriculum Vitae
permalink: /cv-view/
---

# Curriculum Vitae

<p>
  <a href="{{ '/Mofart_Curriculum_Vitae.pdf' | relative_url }}"
     download="Mofart_Curriculum_Vitae.pdf">
    Download CV (PDF)
  </a>
</p>

<div id="pdf-viewer"></div>

<script type="module">
  import * as pdfjsLib from
    'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.min.mjs';

  pdfjsLib.GlobalWorkerOptions.workerSrc =
    'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.worker.min.mjs';

  const url = "{{ '/Mofart_Curriculum_Vitae.pdf' | relative_url }}";
  const viewer = document.getElementById('pdf-viewer');

  try {
    const pdf = await pdfjsLib.getDocument(url).promise;

    for (let i = 1; i <= pdf.numPages; i++) {
      const page = await pdf.getPage(i);
      const viewport = page.getViewport({ scale: 1.8 });

      const canvas = document.createElement('canvas');
      const context = canvas.getContext('2d');

      canvas.width = viewport.width;
      canvas.height = viewport.height;

      canvas.style.width = '100%';
      canvas.style.height = 'auto';
      canvas.style.marginBottom = '20px';
      canvas.style.border = '1px solid #ddd';

      viewer.appendChild(canvas);

      await page.render({
        canvasContext: context,
        viewport: viewport
      }).promise;
    }
  } catch (error) {
    viewer.textContent =
      'Unable to display the CV. Please use the download link above.';
  }
</script>




