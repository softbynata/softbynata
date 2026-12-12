<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/header-dark.svg">
  <img alt="Natalia M" src="art/header-light.svg">
</picture>

<!--
╔══════════════════════════════════════════════════════════════╗
║                   GITHUB PROFILE README                      ║
║                 Replace all placeholders                     ║
╚══════════════════════════════════════════════════════════════╝
-->



<!-- 🌷 INTRODUCTION -->
<h1 align="center">
  Hey there, I'm <a href="https://github.com/[YOUR_USERNAME]">Natalia </a> 👋
</h1>

<h3 align="center">
  ✨ Developer | 💻 Cibersecurity | 🌸 Learner
</h3>

<!-- ⌨️ ANIMATED TYPING -->
<p align="center">
  <a href="https://github.com/softbynata">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=EF93C4&center=true&vCenter=true&width=600&lines=Welcome+to+my+GitHub+profile!;Passionate+about+technology+%E2%9C%A8;Building+creative+digital+experiences;Always+learning+and+growing+%F0%9F%8C%B8" alt="Typing SVG">
  </a>
</p>

<!-- 💗 PROFILE BADGES -->
<p align="center">
  <img src="https://img.shields.io/github/followers/softbynata?label=Followers&style=for-the-badge&color=EF93C4&labelColor=1A1B27" alt="Followers">
  <img src="https://img.shields.io/github/stars/softbynata?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=1A1B27" alt="Stars">
  <img src="https://komarev.com/ghpvc/?username=softbynata&label=Profile%20Views&color=FF69B4&style=for-the-badge" alt="Profile Views">
</p>

<br>

<!-- 🌸 ABOUT ME -->
<h2 align="center">🌷 About Me</h2>

<table align="center" width="100%" border="0">
<tr>
<td width="65%" valign="middle">

### Hi, I'm Natalia! 💗

I'm a **developer and I love cibersecurity** passionate about technology, creativity, and continuous learning.

- 🌱 Currently learning **cibersecurity**
  - 🎯 Interested in **AI**
- ✨ Exploring **Cibersecurity**
- 💡 Always looking for opportunities to grow.
- 📍 Based in **Colombia**

> " The only impossible thing is what you don't try. "

</td>
<td width="35%" align="center" valign="middle">

<img src="[YOUR_PROFILE_IMAGE_URL]" width="250" alt="About Me Illustration">

</td>
</tr>
</table>

<br>

<!-- 💻 TECH STACK -->
<h2 align="center">🛠️ Tech Stack & Tools</h2>

<p align="center">
  <b>Languages</b>
  <br><br>
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,python,java,cpp&theme=light" alt="Programming Languages">
</p>

<p align="center">
  <b>Frameworks & Libraries</b>
  <br><br>
  <img src="https://skillicons.dev/icons?i=react,nodejs,express,bootstrap,tailwind,spring&theme=light" alt="Frameworks">
</p>

<p align="center">
  <b>Databases & Tools</b>
  <br><br>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,git,github,vscode,docker,figma&theme=light" alt="Tools">
</p>

<p align="center">
  <i>Always exploring new technologies and tools! ✨</i>
</p>

<br>

<!-- 📊 GITHUB STATISTICS -->
<h2 align="center">📊 GitHub Analytics</h2>

<p align="center">
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=softbynata]&show_icons=true&hide_border=true&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&ring_color=EF93C4&include_all_commits=true&count_private=true" alt="GitHub Stats">

  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=softbynata&layout=compact&hide_border=true&bg_color=0D1117&title_color=EF93C4&text_color=F8BBD0" alt="Top Languages">
</p>

<br>

<!-- 🔥 GITHUB STREAK -->
<h2 align="center">🔥 Contribution Streak</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=softbynata&theme=transparent&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&currStreakNum=FF69B4&sideNums=F8BBD0&dates=F8BBD0" alt="GitHub Streak">
</p>

<br>

<!-- 🌸 ACTIVITY GRAPH -->
<h2 align="center">🌸 Contribution Activity</h2>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=softbynata&bg_color=0D1117&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&area_color=EF93C4&hide_border=true" width="100%" alt="Contribution Activity Graph">
</p>

<br>

<!-- 🐍 CONTRIBUTION SNAKE -->
<h2 align="center">🐍 Watch My Contributions Get Eaten!</h2>

<p align="center">
  <img src="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-contribution-grid-snake-pink.svg" alt="Contribution Snake Animation" width="100%">
</p>

<!--
To enable the contribution snake:

1. Create a repository named exactly [YOUR_USERNAME].
2. Create the directory .github/workflows/
3. Create a file named snake.yml.
4. Add the following GitHub Action workflow.
5. Enable GitHub Actions in your repository.
-->

<!--
File: .github/workflows/snake.yml

name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-pink.svg?palette=github-light&color_snake=%23EF93C4&color_dots=%23F8BBD0,%23F4A6CD,%23EF93C4,%23FF69B4,%23D63384

      - name: Deploy to Output Branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-->

<br>


<!-- 🌷 FOOTER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=150&section=footer" width="100%" alt="Pink Waving Footer">
</p>

<h3 align="center">
  💗 Thanks for visiting my profile!
</h3>

<p align="center">
  <i>Made with love, creativity & a little bit of pink. 🌸</i>
</p>

<p align="center">
  <b>⭐ Don't forget to star my repositories if you like my work!</b>
</p>
