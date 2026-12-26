---
layout: default
title: Curriculum Vitae
permalink: /cv-view/
---

# Curriculum Vitae

<p>
  <a href="/Mofart_Curriculum_Vitae.pdf"
     download="Mofart_Curriculum_Vitae.pdf">
    Download CV (PDF)
  </a>
</p>

<div id="cv-status">Loading Curriculum Vitae...</div>
<div id="cv-container"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

<script>
  pdfjsLib.GlobalWorkerOptions.workerSrc =
    "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

  const pdfURL = "/Mofart_Curriculum_Vitae.pdf";
  const container = document.getElementById("cv-container");
  const status = document.getElementById("cv-status");

  async function displayCV() {
    try {
      const pdf = await pdfjsLib.getDocument(pdfURL).promise;

      for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const viewport = page.getViewport({ scale: 2 });

        const canvas = document.createElement("canvas");
        const context = canvas.getContext("2d");

        canvas.width = viewport.width;
        canvas.height = viewport.height;

        canvas.style.display = "block";
        canvas.style.width = "100%";
        canvas.style.height = "auto";
        canvas.style.marginBottom = "20px";
        canvas.style.border = "1px solid #dddddd";

        container.appendChild(canvas);

        await page.render({
          canvasContext: context,
          viewport: viewport
        }).promise;
      }

      status.style.display = "none";

    } catch (error) {
      status.textContent = "Unable to display CV. Please try refreshing.";
      console.error(error);
    }
  }

  displayCV();
</script>





