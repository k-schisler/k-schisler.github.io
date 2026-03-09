---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/2025-03-08-KaitlynSchisler-Resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: stacked-peaks.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        I’m a MSc student in Biological Data Science, interested in genomics, metagenomics, microbiome science, and health-related data. 

        This site is a living portfolio of what I’m learning and building—projects, skills, and the occasional deep dive into a dataset.

        Many of the projects I've been passionate about recently involve health datasets and the patterns within them, whether it's the microbes in the gut with colorectal cancer, or how much your relationship actually affects your heart. My eyes are already wandering to my next project, with how different forms of birth control might effect microbial compositions of the female reproductive system!

        I'm very interested in collaborative opportunities, and if you think we might be a great fit, please don't be afraid to reach out! 😃
    design:
      columns: '1'
      
---
