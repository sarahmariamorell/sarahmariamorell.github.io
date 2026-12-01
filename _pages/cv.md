---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 4
cv_pdf: /assets/pdf/CV_Morell.pdf
---

<a href="{{ page.cv_pdf | relative_url }}" target="_blank" class="btn btn-sm z-depth-0" role="button">
  <i class="fa-solid fa-file-pdf"></i> Download my CV here
</a>

<object data="{{ page.cv_pdf | relative_url }}" type="application/pdf" style="width: 100%; height: 90vh;">
  <p>Your browser can't display the PDF. <a href="{{ page.cv_pdf | relative_url }}">Download it here</a>.</p>
</object>