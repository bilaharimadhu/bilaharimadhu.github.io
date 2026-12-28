<!DOCTYPE html>
<!--
  PERSONAL RESEARCH WEBSITE for Bilahari Madhu  (single file: index.html)
  ------------------------------------------------------------------------
  HTML  (<body>)  -> the words and structure
  CSS   (<style>) -> colours, fonts, layout
  No JavaScript, no images, no icons. The four corner links on the front
  page jump down to each section of the same page.
  To edit: change the words between tags. Colours are in ":root" below.
-->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>Bilahari Madhu | Researcher</title>
  <meta name="description" content="Bilahari Madhu is a researcher working on platform labour, algorithmic management, and AI with humans in the loop in India.">

  <!-- EB Garamond, a free web version of Garamond -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">

  <style>
    /* ---------- COLOURS AND FONT ---------- */
    :root {
      --bg:    #FFFFFF;
      --ink:   #000000;
      --muted: #555555;   /* for secondary text; change to #000 for pure black */
      --rule:  #000000;
      --font:  "EB Garamond", Garamond, "Cormorant Garamond", Georgia, serif;
    }

    /* ---------- BASE ---------- */
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { margin: 0; background: var(--bg); color: var(--ink); font-family: var(--font); font-size: 1.3rem; line-height: 1.6; }
    a { color: var(--ink); text-underline-offset: 4px; }
    a:hover { text-decoration-thickness: 2px; }
    a:focus-visible { outline: 2px solid var(--ink); outline-offset: 4px; }

    /* ---------- FRONT PAGE: name in the middle, a link in each corner ---------- */
    .hero { position: relative; min-height: 100vh; min-height: 100svh; display: grid; place-items: center; padding: 1.5rem; }
    .hero h1 { margin: 0; font-weight: 400; font-size: clamp(2.8rem, 9vw, 6.5rem); line-height: 1.05; letter-spacing: -0.01em; text-align: center; }
    .hero p { margin: 1.2rem auto 0; max-width: 28rem; text-align: center; font-style: italic; color: var(--muted); font-size: clamp(1.1rem, 2.4vw, 1.35rem); line-height: 1.4; }
    .hero .name { text-align: center; }

    .corner { position: absolute; padding: 1.5rem 1.75rem; font-size: 1.2rem; font-style: italic; text-decoration: none; }
    .corner:hover { text-decoration: underline; text-underline-offset: 4px; }
    .tl { top: 0; left: 0; }
    .tr { top: 0; right: 0; }
    .bl { bottom: 0; left: 0; }
    .br { bottom: 0; right: 0; }
    @media (max-width: 520px) { .corner { padding: 1.1rem 1.1rem; font-size: 1.05rem; } }

    /* ---------- SECTIONS ---------- */
    section { max-width: 760px; margin: 0 auto; padding: 5rem 1.5rem; border-top: 1px solid var(--rule); }
    .head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 2rem; }
    h2 { margin: 0; font-weight: 400; font-size: clamp(2.2rem, 5vw, 3rem); line-height: 1.1; }
    .top { font-size: 1rem; font-style: italic; }
    h3 { margin: 2.8rem 0 .3rem; padding-bottom: .35rem; font-size: 1.3rem; font-weight: 600; border-bottom: 1px solid var(--rule); }
    h3:first-of-type { margin-top: 0; }
    section p { margin: 0 0 1.1rem; }

    /* Entries: date on the left, details on the right */
    .entry { display: grid; grid-template-columns: 140px 1fr; gap: 1rem; padding: .9rem 0; }
    .when { font-style: italic; color: var(--muted); font-size: 1.05rem; padding-top: .2rem; }
    .entry h4 { margin: 0 0 .2rem; font-size: 1.25rem; font-weight: 500; line-height: 1.3; }
    .entry p { margin: 0 0 .35rem; font-size: 1.1rem; color: var(--muted); }
    .entry ul { margin: .4rem 0 0; padding-left: 1.1rem; font-size: 1.1rem; color: var(--muted); }
    .entry li { margin-bottom: .35rem; }
    .me { color: var(--ink); font-weight: 600; }     /* your name in author lists */
    .links { font-size: 1.05rem; }
    .links a { margin-right: 1.1rem; }
    @media (max-width: 560px) { .entry { grid-template-columns: 1fr; gap: .1rem; } }

    .interests { margin: 1.4rem 0 0; font-style: italic; color: var(--muted); }

    footer { max-width: 760px; margin: 0 auto; padding: 2rem 1.5rem 3rem; border-top: 1px solid var(--rule); font-size: 1rem; color: var(--muted); }

    @media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
  </style>
</head>

<body>

  <!-- ================= FRONT PAGE ================= -->
  <header class="hero" id="top">
    <a class="corner tl" href="#about">About</a>
    <a class="corner tr" href="#publications">Publications</a>
    <a class="corner bl" href="#experience">Experience</a>
    <a class="corner br" href="#contact">Contact</a>

    <div class="name">
      <h1>Bilahari Madhu</h1>
      <p>Researcher of platform labour, algorithmic management, and AI with humans in the loop</p>
    </div>
  </header>


  <!-- ================= ABOUT ================= -->
  <section id="about">
    <div class="head"><h2>About</h2><a class="top" href="#top">Top</a></div>

    <p>My work looks at gig and platform work, algorithmic management, and the role of humans in AI-enabled systems. It is mostly qualitative: in-depth interviews and fieldwork with workers, alongside policy analysis.</p>
    <p>From 2022 to 2025 I was a Research Associate on Fairwork India at the International Institute of Information Technology Bangalore, where I led fieldwork in Kerala. I now work with Adalat AI on the adoption of AI tools in Kerala&rsquo;s courts, and I serve on a Government of Kerala technical committee on the online food delivery sector.</p>
    <p class="interests">Interests: artificial intelligence and humans in the loop, technology and development, digital geography.</p>

    <h3>Skills</h3>
    <div class="entry"><div class="when">Methods</div><div><p>Qualitative data collection and analysis, in-depth interviews, household surveys, mixed-methods research design, secondary data analysis, policy analysis.</p></div></div>
    <div class="entry"><div class="when">Software</div><div><p>R, EViews, Zotero, Google Workspace, Microsoft Office.</p></div></div>
    <div class="entry"><div class="when">Languages</div><div><p>Malayalam (native), English (fluent), Hindi (conversational).</p></div></div>

    <h3>Volunteering</h3>
    <div class="entry">
      <div class="when">2016 &ndash; 2019</div>
      <div>
        <h4>Teaching volunteer</h4>
        <p>Age-Friendly Initiative, Sacred Heart College, Thevara. Delivered digital literacy training to senior citizens, covering basic computing, internet skills, social media and spoken English.</p>
      </div>
    </div>
  </section>


  <!-- ================= PUBLICATIONS ================= -->
  <section id="publications">
    <div class="head"><h2>Publications</h2><a class="top" href="#top">Top</a></div>
    <p>Also listed on <a href="https://orcid.org/0009-0008-4929-5301">ORCID</a>.</p>

    <h3>Peer-reviewed journal articles</h3>
    <div class="entry">
      <div class="when">2025</div>
      <div>
        <h4>The developmental possibilities of gig work on digital platforms: The limits to the hope and hype in India</h4>
        <p>Parthasarathy, B., Srinivasan, J., <span class="me">Bilahari, M.</span>, Kalita, R., Neerukonda, M., Balaraj, M., Singh, A., &amp; Graham, M. <em>The Indian Journal of Labour Economics</em>, 68(2), 569&ndash;587.</p>
        <div class="links"><a href="https://doi.org/10.1007/s41027-024-00522-4">DOI</a></div>
      </div>
    </div>

    <h3>Book chapters</h3>
    <div class="entry">
      <div class="when">2026</div>
      <div>
        <h4>&ldquo;Humans in the loop&rdquo;: Insights from algorithmic management on digital labour platforms in India</h4>
        <p>Parthasarathy, B., Mathew, T., &amp; <span class="me">Madhu, B.</span> In C. El Morr, A. George, &amp; V. Mago (Eds.), <em>Shaping AI: Ethics, Society, and the Future of Technology</em> (pp. 103&ndash;114). Springer Nature Switzerland.</p>
        <div class="links"><a href="https://doi.org/10.1007/978-3-032-22368-5_8">DOI</a></div>
      </div>
    </div>
    <div class="entry">
      <div class="when">In press</div>
      <div>
        <h4>Platform work in place: Labour regulation and the political economy of gig work in Kerala</h4>
        <p>Parthasarathy, B., Mathew, T., &amp; <span class="me">Madhu, B.</span> In <em>KILE Research Monograph Series</em>. The Kerala Institute of Labour and Employment.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">In press</div>
      <div>
        <h4>Between the digital and the manual: Automation and algorithmic management in Indian warehouses</h4>
        <p>Parthasarathy, B., <span class="me">Bilahari, M.</span>, &amp; Hanbal, R. In <em>From Taylorism to algorithmic management</em>. International Labour Organization.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">In press</div>
      <div>
        <h4>The promise of flexibility, the experience of precarity: Gig work on digital platforms in India</h4>
        <p>Parthasarathy, B., Kalita, R., <span class="me">Bilahari, M.</span>, Mathew, T., Balaraj, M., Neerukonda, M., Srinivasan, J., &amp; Graham, M. In R. Srivastava &amp; B. Dhar (Eds.), <em>India Social Development Report 2025</em>. Oxford University Press.</p>
      </div>
    </div>

    <h3>Research reports</h3>
    <div class="entry">
      <div class="when">2024</div>
      <div>
        <h4>Fairwork India Ratings 2024: Labour Standards in the Platform Economy</h4>
        <p>Parthasarathy, B., Srinivasan, J., Neerukonda, M., <span class="me">Bilahari, M.</span>, Kalita, R., Balaraj, M., Mathew, T., Singh, A., Bertollini, A., &amp; Graham, M. IIIT Bangalore; Oxford Internet Institute.</p>
        <div class="links"><a href="https://fairwork.oii.ox.ac.uk/wp-content/uploads/sites/11/2024/10/Fairwork_India_Report_2024.pdf">Report (PDF)</a></div>
      </div>
    </div>
    <div class="entry">
      <div class="when">2023</div>
      <div>
        <h4>Fairwork India Ratings 2023: Labour Standards in the Platform Economy</h4>
        <p>Parthasarathy, B., Srinivasan, J., Neerukonda, M., <span class="me">Bilahari, M.</span>, Singh, A., Kalita, R., Balaraj, M., Dattani, K., Krishan, A., Ustek-Spilda, F., &amp; Graham, M. IIIT Bangalore; Oxford Internet Institute.</p>
        <div class="links"><a href="https://fairwork.oii.ox.ac.uk/wp-content/uploads/sites/11/2023/11/Fairwork-India-Report-2023.pdf">Report (PDF)</a></div>
      </div>
    </div>
    <div class="entry">
      <div class="when">2022</div>
      <div>
        <h4>Fairwork India Ratings 2022: Labour Standards in the Platform Economy</h4>
        <p>Parthasarathy, B., Srinivasan, J., Neerukonda, M., Mahuli, A., <span class="me">Bilahari, M.</span>, Kain, D., Taduri, P., Ustek-Spilda, F., Dattani, K., &amp; Graham, M. IIIT Bangalore; Oxford Internet Institute.</p>
        <div class="links"><a href="https://fairwork.oii.ox.ac.uk/wp-content/uploads/sites/11/2025/09/221223_fairwork_india-report-2022_RZ_red_edits_10.pdf">Report (PDF)</a></div>
      </div>
    </div>

    <h3>Conference papers</h3>
    <div class="entry">
      <div class="when">Sep 2026</div>
      <div>
        <h4>The human labour force in supply chains: Digital technologies and warehouse automation in India</h4>
        <p>Parthasarathy, B., &amp; <span class="me">Bilahari, M.</span> 9th Annual Conference of the International Network on Digital Labour (INDL-9), International Labour Organization, Geneva, Switzerland.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">Nov 2025</div>
      <div>
        <h4>Automation and humans in the loop: Algorithmic management on digital labour platforms in India</h4>
        <p><span class="me">Bilahari, M.</span>, Kalita, R., Mathew, T., Parthasarathy, B., Srinivasan, J., &amp; Graham, M. 19th Globelics International Conference, Pretoria, South Africa.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">Jul 2025</div>
      <div>
        <h4>Bridging the regulatory gap: Lessons for the governance of digital platform work from gig work in older sectors in India</h4>
        <p>Mathew, T., Kalita, R., <span class="me">Bilahari, M.</span>, Parthasarathy, B., &amp; Srinivasan, J. 9th Regulating for Decent Work Conference, International Labour Organization, Geneva, Switzerland.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">Jan 2025</div>
      <div>
        <h4>Unravelling the implications of algorithmic management on digital labour platforms in urban labour markets</h4>
        <p><span class="me">Bilahari, M.</span>, &amp; Kalita, R. <em>AI and the City: Understanding New Applications in Urban Environments</em>. School of Cities India (University of Toronto) and IIIT Bangalore, Bangalore, India.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">Oct 2023</div>
      <div>
        <h4>Transcending the formal-informal divide in gig work on digital platforms: The evidence from India</h4>
        <p>Parthasarathy, B., Srinivasan, J., Neerukonda, M., <span class="me">Bilahari, M.</span>, Taduri, P., Mahuli, A., Ustek-Spilda, F., Dattani, K., &amp; Graham, M. 18th Globelics International Conference, Gulati Institute of Finance and Taxation, Thiruvananthapuram, India.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">May 2023</div>
      <div>
        <h4>The future and present of gig work in India</h4>
        <p>Srinivasan, J., &amp; <span class="me">Bilahari, M.</span> International Labour Conclave 2023. Labour and Skills Department, Government of Kerala, and Kerala State Planning Board, Thiruvananthapuram, India.</p>
      </div>
    </div>

    <h3>Thesis</h3>
    <div class="entry">
      <div class="when">2021</div>
      <div>
        <h4>Development and resistance: A case study of the LPG terminal project at Puthuvype, Kerala</h4>
        <p><span class="me">Bilahari, M.</span> Master&rsquo;s thesis, Indian Institute of Technology Hyderabad.</p>
      </div>
    </div>
  </section>


  <!-- ================= EXPERIENCE ================= -->
  <section id="experience">
    <div class="head"><h2>Experience</h2><a class="top" href="#top">Top</a></div>

    <h3>Positions</h3>
    <div class="entry">
      <div class="when">Nov 2026 &ndash; now</div>
      <div>
        <h4>State Associate, Kerala (Consultant)</h4>
        <p>Adalat AI</p>
        <ul><li>Monitoring the deployment and adoption of AI tools for judges and court staff across courts in Kerala, and tracking their impact on case disposal rates.</li></ul>
      </div>
    </div>
    <div class="entry">
      <div class="when">2024 &ndash; now</div>
      <div>
        <h4>Member, Technical Committee</h4>
        <p>Labour and Skills Department, Government of Kerala</p>
        <ul><li>Formulating guidelines on service and wage provisions in the online food delivery sector.</li></ul>
      </div>
    </div>
    <div class="entry">
      <div class="when">Jun 2022 &ndash; Jun 2025</div>
      <div>
        <h4>Research Associate, Fairwork India</h4>
        <p>Centre for Information Technology and Public Policy, International Institute of Information Technology Bangalore. Supervisors: Dr Balaji Parthasarathy and Dr Janaki Srinivasan.</p>
        <ul>
          <li>Contributed to the full research process, including designing and running a qualitative study of labour conditions in the platform economy, engaging 440+ gig workers and 10+ platform companies each year across five Indian cities.</li>
          <li>Led fieldwork in Kerala, conducting 350+ in-depth interviews with gig workers on ride-hailing, food delivery, e-commerce and domestic service platforms.</li>
          <li>Co-authored three Fairwork India Ratings reports (2022&ndash;2024), a peer-reviewed journal article, several book chapters, and conference papers on gig work, algorithmic management and platform governance.</li>
          <li>Supported legislative processes in Kerala and Karnataka, including a policy workshop convened by the Kerala Labour Commissionerate.</li>
        </ul>
      </div>
    </div>
    <div class="entry">
      <div class="when">2018</div>
      <div>
        <h4>Research Intern</h4>
        <p>Centre for Development Studies. Supervisor: Dr Irudaya Rajan.</p>
        <ul><li>Conducted structured household surveys in Ernakulam, Kerala, for the Kerala Migration Survey 2018, funded by the Government of Kerala, Columbia University and the World Bank.</li></ul>
      </div>
    </div>

    <h3>Education</h3>
    <div class="entry">
      <div class="when">2019 &ndash; 2021</div>
      <div>
        <h4>M.A. Development Studies</h4>
        <p>Indian Institute of Technology Hyderabad. CGPA 9.55 / 10. Supervisor: Dr Amrita Datta.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">2016 &ndash; 2019</div>
      <div>
        <h4>B.A. Economics</h4>
        <p>Sacred Heart College, Thevara (Mahatma Gandhi University, Kottayam). CGPA 8.19 / 10.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">2021</div>
      <div>
        <h4>Certification: Introduction to R Programming and Data Analytics</h4>
        <p>Vinod Gupta School of Management, Indian Institute of Technology Kharagpur.</p>
      </div>
    </div>

    <h3>Policy engagement</h3>
    <div class="entry">
      <div class="when">Aug 2024</div>
      <div>
        <h4>Workshop on the Kerala Gig Workers Bill 2024</h4>
        <p>Invited participant. Office of the Labour Commissioner, Government of Kerala, Thiruvananthapuram.</p>
      </div>
    </div>
    <div class="entry">
      <div class="when">May 2023</div>
      <div>
        <h4>International Seminar on Digital Platform-based Economy: Policy and Regulatory Landscape in Asia</h4>
        <p>Invited participant. DataSense at iSocial, Fairwork Foundation and Berlin Institute for Social Science, Dhaka, Bangladesh.</p>
      </div>
    </div>
  </section>


  <!-- ================= CONTACT ================= -->
  <section id="contact">
    <div class="head"><h2>Contact</h2><a class="top" href="#top">Top</a></div>
    <p>For collaborations, questions about my work, or speaking invitations, please write. References are available on request.</p>

    <div class="entry"><div class="when">Email</div><div><a href="mailto:bilahari.madhu@gmail.com">bilahari.madhu@gmail.com</a></div></div>
    <div class="entry"><div class="when">ORCID</div><div><a href="https://orcid.org/0009-0008-4929-5301">0009-0008-4929-5301</a></div></div>
    <!-- Upload your CV to the same folder and name it cv.pdf for this link to work -->
    <div class="entry"><div class="when">CV</div><div><a href="cv.pdf">Download (PDF)</a></div></div>
    <div class="entry"><div class="when">Location</div><div>Kerala, India</div></div>
  </section>

  <footer>&copy; Bilahari Madhu</footer>

</body>
</html>
