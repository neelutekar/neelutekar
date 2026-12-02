<!-- ===================== BANNER (light / dark) ===================== -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;color=0:2b1a24,50:8f3d67,100:EF93C4&amp;height=200&amp;section=header&amp;text=Neel%20Utekar&amp;fontSize=52&amp;fontColor=ffffff&amp;fontAlignY=38&amp;animation=fadeIn" />
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;color=0:F8BBD0,50:EF93C4,100:FF69B4&amp;height=200&amp;section=header&amp;text=Neel%20Utekar&amp;fontSize=52&amp;fontColor=ffffff&amp;fontAlignY=38&amp;animation=fadeIn" />
  <img width="100%" alt="banner" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:2b1a24,50:8f3d67,100:EF93C4&amp;height=200&amp;section=header&amp;text=Neel%20Utekar&amp;fontSize=52&amp;fontColor=ffffff&amp;fontAlignY=38&amp;animation=fadeIn" />
</picture>

<!-- ===================== TITLE + TYPING ===================== -->
<h1 align="center">Hey there, I'm Neel Utekar 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=22&amp;pause=1000&amp;color=FF69B4&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=B.Tech+Computer+Engineering+Student;Intern+%40+JNPA+Vigilance+Department;Full-Stack+Developer;Cybersecurity+Enthusiast;Always+learning,+always+building" alt="Typing SVG" />
</p>

<!-- ===================== PINK BADGES ===================== -->
<p align="center">
  <a href="https://github.com/neelutekar?tab=followers"><img src="https://img.shields.io/github/followers/neelutekar?label=Followers&amp;style=for-the-badge&amp;color=EF93C4&amp;labelColor=2b1a24&amp;logo=github&amp;logoColor=F8BBD0" /></a>
  <a href="https://github.com/neelutekar?tab=repositories"><img src="https://img.shields.io/github/stars/neelutekar?label=Stars&amp;style=for-the-badge&amp;color=FF69B4&amp;labelColor=2b1a24&amp;logo=github&amp;logoColor=F8BBD0" /></a>
  <img src="https://komarev.com/ghpvc/?username=neelutekar&amp;label=Profile+Views&amp;color=F8BBD0&amp;style=for-the-badge" />
</p>

<br>

<!-- ===================== ABOUT ME ===================== -->
<h2 align="center">💖 About Me</h2>

<table align="center">
  <tr>
    <td width="65%" valign="middle">
      <p>👋 Hi! I'm <b>Neel Utekar</b>, a <b>B.Tech Computer Engineering</b> student passionate about technology, innovation and cybersecurity.</p>
      <p>💼 Currently an <b>Intern in the Vigilance Department at JNPA</b> (Jawaharlal Nehru Port Authority)</p>
      <p>🔭 Building the <b>Vigilance Clearance Portal</b>, an in-house web app with Python, Flask &amp; SQLite</p>
      <p>📈 Previously a <b>Business Operations &amp; Data Intern</b> at My Assets Saarthi</p>
      <p>🌱 Currently sharpening <b>Data Structures &amp; Algorithms in Java</b> and <b>full-stack development</b></p>
      <p>🤝 Love hackathons, teamwork and building real-world solutions</p>
      <p>📫 Reach me at <b>neelutekar@gmail.com</b></p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://github.com/neelutekar.png" width="100%" alt="Neel Utekar" style="border-radius:50%" />
    </td>
  </tr>
</table>

<br>

<!-- ===================== TECH STACK ===================== -->
<h2 align="center">🛠️ Tech Stack</h2>

<!-- Edit the list after ?i= to match your skills. All icon names: https://skillicons.dev -->
<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,java,py,js,html,css,latex,spring,maven,django,flask,fastapi,nodejs,nextjs,vite,bootstrap,flutter,mysql,mongodb,firebase,gcp,vercel,netlify,git,github,figma&amp;perline=8&amp;theme=dark" alt="tech stack" />
</p>

<br>

<!-- ===================== GITHUB STATS ===================== -->
<h2 align="center">📊 GitHub Streak &amp; Activity</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=neelutekar&amp;background=0d1117&amp;border=EF93C4&amp;stroke=EF93C4&amp;ring=FF69B4&amp;fire=EF93C4&amp;currStreakNum=F8BBD0&amp;sideNums=F8BBD0&amp;currStreakLabel=FF69B4&amp;sideLabels=EF93C4&amp;dates=F8BBD0" alt="streak stats" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=neelutekar&amp;bg_color=0d1117&amp;color=F8BBD0&amp;line=FF69B4&amp;point=EF93C4&amp;area=true&amp;area_color=EF93C4&amp;title_color=FF69B4&amp;hide_border=true" alt="activity graph" />
</p>

<br>

<!-- ===================== CONTRIBUTION SNAKE ===================== -->
<h2 align="center">🐍 Contribution Snake</h2>

<!--
  HOW TO ENABLE THE SNAKE:
  1. In this repo, create the file .github/workflows/snake.yml
  2. Paste this into it and commit:

  name: Generate Snake
  on:
    schedule:
      - cron: "0 0 * * *"
    workflow_dispatch:
  permissions:
    contents: write
  jobs:
    generate:
      runs-on: ubuntu-latest
      steps:
        - uses: Platane/snk@v3
          with:
            github_user_name: ${{ github.repository_owner }}
            outputs: |
              dist/snake-pink.svg?palette=github-dark&color_snake=#FF69B4&color_dots=#161b22,#5c2b45,#8f3d67,#c4558c,#EF93C4
              dist/snake-pink-light.svg?color_snake=#FF69B4&color_dots=#ebedf0,#F8BBD0,#EF93C4,#e06fa8,#FF69B4
        - uses: crazy-max/ghaction-github-pages@v4
          with:
            target_branch: output
            build_dir: dist
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  3. Go to Actions > Generate Snake > Run workflow
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neelutekar/neelutekar/output/snake-pink.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/neelutekar/neelutekar/output/snake-pink-light.svg" />
    <img width="100%" alt="contribution snake" src="https://raw.githubusercontent.com/neelutekar/neelutekar/output/snake-pink.svg" />
  </picture>
</p>

<br>

<!-- ===================== CONNECT ===================== -->
<h2 align="center">🌸 Connect With Me</h2>

<p align="center">
  <a href="https://linkedin.com/in/neel-utekar"><img src="https://img.shields.io/badge/LinkedIn-FF69B4?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="https://x.com/imNeelUtekar"><img src="https://img.shields.io/badge/X-EF93C4?style=for-the-badge&amp;logo=x&amp;logoColor=white" /></a>
  <a href="mailto:neelutekar@gmail.com"><img src="https://img.shields.io/badge/Email-EF93C4?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" /></a>
</p>

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:EF93C4,50:8f3d67,100:2b1a24&amp;height=120&amp;section=footer" />
</p>
