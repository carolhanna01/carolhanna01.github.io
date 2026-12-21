---
# Leave the homepage title empty to use the site title
title: ''
# summary: ''
# date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '1rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      # text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Curriculum Vitae
        url: uploads/resume.pdf
      headings:
        about: '👋 About Me'
        education: false
        interests: ''
      # Project cards under Interests: shows the pages in content/projects/
      projects:
        title: Featured Projects
      # News list under the profile links: add new items at the top, one line each
      news:
        title: '📰 News'
        text: |-
          - **Dec 2026**: Our workshop proposal [GenGI](https://geneticimprovementofsoftware.com/events/cec2027) accepted at CEC 2027.
          - **Nov 2026**: I joined the programme committee of ISSTA 2027 (Research Track).
          - **Nov 2026**: I joined the School of Informatics at the University of Edinburgh as a Lecturer (Assistant Professor) in Software Engineering.
          - **Oct 2026**: My PhD thesis wins the [2026 UCL Departmental Best Thesis](https://www.ucl.ac.uk/engineering/news/2026/oct/ucl-computer-science-celebrates-staff-and-doctoral-research-award-winners) Award (runner-up).
          - **Oct 2026**: I served on the programme committee of ASE 2026 (Research Track, and Tools and Datasets Track).
          - **Sep 2026**: I joined the programme committee of ICST 2027 (Research Track).
          - **Aug 2026**: I joined the programme committee of ICPC 2027 (Early Research Achievements Track).
          - **Jul 2026**: I co-chaired the SSBSE 2026 Challenge Track and served on the Research Track programme committee.
          - **Jul 2026**: I served on the programme committee of FSE 2026 (Artifacts Track).
          - **Jun 2026**: I completed my PhD in Computer Science at UCL, passing without corrections.
          - **Jun 2026**: Our paper [Hot Fixing in the Wild](/publications/hotfixwild/) was published at EASE 2026.
          - **Jun 2026**: I served on the programme committee of the EQUISA 2026 workshop.
          - **May 2026**: Our paper [A Mixed-Method Study of Hot Fixing in Industry](/publications/mixedmethodzuhlke/) was published in ACM TOSEM.
          - **Apr 2026**: Two papers at the GI Workshop @ ICSE 2026, on [repairing transpiled code](/publications/transpilationgi/) and [improving a parallel GP interpreter](/publications/gpinterpreter/).
          - **Apr 2026**: I served on the junior programme committee of MSR 2026.
          - **Nov 2025**: Papers at ASE 2025 on [LLM-guided genetic improvement](/publications/llminginier/), SSBSE 2025 on [optimised fitness functions](/publications/optimizedfitnessfuncs/), and A-Mobile 2025 on [Kotlin–Swift transpilation](/publications/kotlintoswift/).
          - **Nov 2025**: I co-chaired the SSBSE 2025 Challenge Track and served on the Research Track programme committee.
          - **Nov 2025**: I served on the programme committee of ASE 2025 (Tool Demonstration Track).
          - **Nov 2025**: I served on the programme committee of the LLM4Sec 2025 workshop.
          - **Sep 2025**: I joined Code SA as a Principal Research Scientist.
          - **Jul 2025**: Our paper [Behind the Hot Fix](/publications/behindthehotfix/) was published at FSE 2025.
          - **Jun 2025**: I served on the programme committee of Internetware 2025 (Tool Demonstration Track).
          - **Apr 2025**: Our paper on [LLM-based code completion](/publications/llmcodecompletion/) won the Best Paper award at the GI Workshop @ ICSE 2025, where we also had a paper on [enhancing software runtime](/publications/rlruntime/).
          - **Apr 2025**: I served on the programme committee of the GI Workshop @ ICSE 2025.
          - **Mar 2025**: Our paper on [reinforcement learning for program repair](/publications/rlingi/) was published in the ASE Journal.
          - **Feb 2025**: Our [review of hot fixing](/publications/litrev/) was published in ACM TOSEM.
          - **Jan 2025**: Our paper on [LLM-based mutations](/publications/llmmutationsingi/) was published in the ASE Journal.
          - **Oct 2024**: Our paper on [LLM explanations for quantum algorithms](/publications/quantumexplanations/) was published at ESEM 2024.
          - **Oct 2024**: I became a Venture Fellow at Creator Fund.
          - **Oct 2024**: I served on the programme committee of ICTSS 2024 (Challenge Track).
          - **Jul 2024**: My paper [Toward Systematizing Hot Fixing](/publications/towardsystemizinghotfix/) was published at FSE 2024.
          - **Jul 2024**: I served on the programme committee of SSBSE 2024 (RENE/NIER Track).
          - **Apr 2024**: I served on the programme committee of the GI Workshop @ ICSE 2024.
          - **Dec 2023**: Two papers at SSBSE 2023, on [LLM-enhanced mutations](/publications/enhancinggiwllms/) and [explanations for LLM patches](/publications/llmexplanations/).
          - **Sep 2023**: Our paper [Hot Patching Hot Fixes](/publications/hotfixasenier/) was presented at ASE 2023.
          - **May 2023**: Our paper on [ChatGPT’s bug fixing performance](/publications/aprgpt/) was presented at the APR Workshop.
          - **Jan 2023**: I started my PhD in Computer Science at UCL.
          
    design:
      css_class: wide-biography
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: sm # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: small # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
        
  # - block: markdown
  #   content:
  #     title: '📚 About me'
  #     subtitle: ''
  #     text: |-
  #       I am a PhD candidate in Computer Science at University College London, where my research explores how automation and AI can make software systems more resilient and adaptive. My work investigates automated repair and improvement through the lens of hot fixing and rapid recovery. Through projects combining search-based, reinforcement learning, and large language model–guided techniques, I study how intelligent systems can reason about, generate, and explain software changes. I have also examined the industrial and human aspects of rapid repair through studies of real-world hot fixing practices.
        
  #       I serve the software engineering community as a reviewer and organizer for top conferences and journals, as well as through teaching at UCL. Alongside my PhD, I work part-time as a Principal Research Scientist at a London-based startup, contributing to their tech stack and services. I am passionate about the startup ecosystem, with experience in venture capital and early-stage deep tech startups.
  #   design:
  #     columns: '1'

  # - block: collection
  #   id: papers
  #   content:
  #     title: All Publications
  #     text: ''
  #     filters:
  #       folders:
  #         - publications
  #       exclude_featured: false
  #   design:
  #     view: citation
  #     show_read_time: false
  #     show_date: false


  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - events
  #   design:
  #     view: card
  # - block: collection
  #   id: news
  #   content:
  #     title: Recent News
  #     subtitle: ''
  #     text: ''
  #     # Page type to display. E.g. post, talk, publication...
  #     page_type: blog
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 10
  #     # Filter on criteria
  #     filters:
  #       author: ''
  #       category: ''
  #       tag: ''
  #       exclude_featured: false
  #       exclude_future: false
  #       exclude_past: false
  #       publication_type: ''
  #     # Choose how many pages you would like to offset by
  #     offset: 0
  #     # Page order: descending (desc) or ascending (asc) date.
  #     order: desc
  #   # design:
  #   #   # Choose a layout view
  #   #   view: card
  #   #   # Reduce spacing
  #   #   spacing:
  #   #     padding: [0, 0, 0, 0]
  # - block: cta-card
  #   demo: true # Only display this section in the HugoBlox Kit demo site
  #   content:
  #     title: 👉 Build your own academic website like this
  #     text: |-
  #       This site is generated by HugoBlox Kit - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

  #       <a class="github-button" href="https://github.com/HugoBlox/kit" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/kit on GitHub">Star</a>

  #       Easily build anything with blocks - no-code required!

  #       From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
  #     button:
  #       text: Get Started
  #       url: https://hugoblox.com/templates/
    # design:
    #   card:
    #     # Card background color (CSS class)
    #     css_class: 'bg-primary-300 dark:bg-primary-700'
    #     css_style: ''
---
