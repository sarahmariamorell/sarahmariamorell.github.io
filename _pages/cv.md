---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 4
cv_pdf: /assets/pdf/CV_Morell.pdf
---

<a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener" aria-label="CV (PDF)" title="CV (PDF)" style="font-size: 2.5rem;">
  <i class="ai ai-cv"></i>
</a>

<object data="{{ page.cv_pdf | relative_url }}" type="application/pdf" style="width: 100%; height: 90vh;">
  <p>Your browser can't display the PDF. <a href="{{ page.cv_pdf | relative_url }}">Download it here</a>.</p>
</object>