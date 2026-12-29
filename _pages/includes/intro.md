{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}
{% assign url_hindex = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio_hindex.json" %}
{% assign url_i10 = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio_i10.json" %}


<p class="jz-lead">
<b>Beyond purely data-driven learning.</b>
I am a Postdoctoral Researcher at the <a href='https://www.camsoxford.ox.ac.uk'>CAMS-Oxford Institute</a>, University of Oxford, working on <b>structured and reliable AI</b>.
My research asks how structured knowledge beyond observed data (geometric, physical, probabilistic and scientific) can shape the representations, generative processes, inference and decisions of learning systems, making them more <b>expressive</b>, <b>generalisable</b>, <b>controllable</b> and <b>reliable</b>.
I bring these methods to <b>biomedicine</b>: modelling virtual anatomy in medical imaging, perception for surgical robotics, and antibody and immune-repertoire analysis in immunology, where data are scarce, heterogeneous and safety-critical.
</p>

<div class="jz-vision">
<div class="jz-vision-col method">
<div class="jz-vision-head"><i class="fas fa-project-diagram"></i> Methodology <span>&middot; Structured &amp; Reliable AI</span></div>
<ul>
{% for t in site.data.tags %}{% if t[1].type == "method" %}<li>{% assign k = t[0] %}{% include tag.html t=k link="true" %}<span class="jz-desc">{{ t[1].desc }}</span></li>
{% endif %}{% endfor %}</ul>
</div>
<div class="jz-vision-col app">
<div class="jz-vision-head"><i class="fas fa-microscope"></i> Applications <span>&middot; Biomedical Questions &amp; Clinical Tasks</span></div>
<ul>
{% for t in site.data.tags %}{% if t[1].type == "app" %}<li>{% assign k = t[0] %}{% include tag.html t=k link="true" %}<span class="jz-desc">{{ t[1].desc }}</span></li>
{% endif %}{% endfor %}</ul>
</div>
</div>

<script>
  // Award icons: hover/focus shows details; tap toggles; keep the popup inside the viewport.
  (function () {
    function place(a) {
      var p = a.querySelector('.jz-award-pop'); if (!p) return;
      p.style.marginLeft = '0px';
      a.classList.remove('jz-below');
      // not enough room above (fixed top menu, or a scrolling box such as News)? open below instead
      var top = 70, box = a.closest('.bottom_box, ul.events');
      if (box) top = Math.max(top, box.getBoundingClientRect().top + 4);
      if (p.getBoundingClientRect().top < top) a.classList.add('jz-below');
      var r = p.getBoundingClientRect(), pad = 8, dx = 0;
      if (r.left < pad) dx = pad - r.left;
      else if (r.right > window.innerWidth - pad) dx = (window.innerWidth - pad) - r.right;
      p.style.marginLeft = dx + 'px';
    }
    document.addEventListener('mouseover', function (e) { var a = e.target.closest && e.target.closest('.jz-award'); if (a) place(a); });
    document.addEventListener('focusin', function (e) { var a = e.target.closest && e.target.closest('.jz-award'); if (a) place(a); });
    document.addEventListener('click', function (e) {
      var a = e.target.closest && e.target.closest('.jz-award');
      document.querySelectorAll('.jz-award.jz-show').forEach(function (x) { if (x !== a) x.classList.remove('jz-show'); });
      if (a) { e.preventDefault(); e.stopPropagation(); a.classList.toggle('jz-show'); place(a); }
    }, true);
  })();
  // Touch devices have no hover: tap the panels to show or hide the topic details.
  (function () {
    document.querySelectorAll('.jz-vision-col').forEach(function (col) {
      col.addEventListener('click', function (e) {
        if (e.target.closest('a')) return;
        col.classList.toggle('jz-open');
      });
    });
  })();
</script>
<div class="jz-bg-row">
<div class="jz-cite"><i>Citation statistics:</i>
<a href='https://scholar.google.com/citations?user=2bNsYR0AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
|
<a href='https://scholar.google.com/citations?user=2bNsYR0AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url_hindex | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=h-index"></a>
|
<a href='https://scholar.google.com/citations?user=2bNsYR0AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url_i10 | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=i10-index"></a>
</div>
<details>
<summary><b>Background</b></summary>
<p>
I obtained a DPhil degree{% include award.html ids="kennedy,cscphd,gbcet" %} at the <a href='https://www.kennedy.ox.ac.uk'>Kennedy institute</a>, University of Oxford, under the supervision of <a href='https://www.kennedy.ox.ac.uk/team/tonia-vincent'>Prof. Tonia Vincent</a>, <a href='https://scholar.google.co.uk/citations?user=jMFx-usAAAAJ'>Dr. Ngee Han Lim</a> and <a href='https://www.bdi.ox.ac.uk/Team/bartek-papiez'>Prof. Bartlomiej W. Papiez</a>, 
a MRes degree{% include award.html ids="hamlyn" %} at the <a href='https://www.imperial.ac.uk/hamlyn-centre'>Hamlyn Center for Robotic Surgery</a>, Imperial College London, under the supervision of <a href='https://imr.sjtu.edu.cn/en/ab_lead/210.html'>Prof. Guang-Zhong Yang</a>, 
and a BEng degree{% include award.html ids="liverpool" %} at University of Liverpool, with my final year project supervised by <a href='https://www.liverpool.ac.uk/electrical-engineering-and-electronics/staff/lin-jiang/'>Dr. Lin Jiang</a> and my second year project supervised by <a href='https://gr.xjtu.edu.cn/web/shusenyang'>Prof. Shusen Yang</a>.
</p>
</details>
</div>
