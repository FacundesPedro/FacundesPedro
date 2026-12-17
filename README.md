<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=26&duration=3000&pause=800&color=37B4F3&center=true&vCenter=true&width=900&lines=Pedro+Facundes;Cybersecurity+%7C+Blue+Team+%26+Red+Team;Fullstack+Dev+%7C+Automation+%7C+DevOps;Building+security+tooling+and+a+self-hosted+SOC" alt="Pedro Facundes Banner" />
</p>
<table align="center" width="100%">
  <tr>
    <td style="vertical-align: top; border: none;">
      <img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExeTJwZXJpd2IxZHMwazNvMzJhcnBpa2s0eWw5ODFvcDBuem12Ymh2YSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/XlPwKH1xNgyjZ7bV7L/giphy.gif" alt="Coding" width="175"/>
    </td>
    <td style="vertical-align: top; border: none;">
      <h2>Hello, Friend 👋</h2>
      <p>
        <img height="36" width="36" src="png_to_gif.gif" alt="Webimon Character" style="vertical-align: middle; margin-right: 6px;"/>
        <b>I'm Pedro Facundes</b>
      </p>
      <ul>
        <li>🛡️ R&amp;D Fellow in Cybersecurity at <b>SENAI CIMATEC</b>, working with Blue Team, Red Team and security automation</li>
        <li>⚙️ Fullstack and DevOps background. I build with Python, Go, TypeScript, Docker and k3s</li>
        <li>🎓 B.Sc. in Computer Engineering, with CRTA and AWS Academy Cloud Foundations certifications</li>
      </ul>
      <p>
        <a href="mailto:pedro.f.facundes1@gmail.com">
          <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
        </a>
        <a href="https://www.linkedin.com/in/pedro-felipe-facundes/" target="_blank">
          <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
        </a>
        <a href="https://github.com/FacundesPedro" target="_blank">
          <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
        </a>
      </p>
    </td>
  </tr>
</table>

---

## 🚩 Featured Projects

- **SOC Open-Source Platform** *(in development)*: a self-hosted SOC stack built from open-source tools instead of proprietary EDR and vulnerability products. It uses Wazuh (EDR + SIEM), Shuffle (SOAR), Greenbone/OpenVAS, nuclei/Nmap/Masscan, NetBox for asset inventory and a Go + React operator Cockpit. The pilot is designed for one 10 vCPU / 16 GB k3s node managing 10 hosts. _Python, Go, React, Docker, k3s_
- [**WordPress Recon Tool**](https://github.com/FacundesPedro/Wordpress-Recon-Tool): a Python tool for reconnaissance and security testing on WordPress and generic web apps. It has 14 modules and 96 steps for passive recon, webapp checks, authenticated testing and gated active checks, with WPScan, Nuclei, Nmap and FFUF integrations. Reports can be written as JSON, Markdown, SARIF, HTML or PDF, and the tool runs in Docker. _Python, httpx, Typer, Docker_
- **Tenable → GLPI Ticket Automation**: Python and Docker automation that creates deduplicated GLPI tickets from Tenable.io findings. It runs in HOURLY or DAILY mode, writes PT-BR descriptions and CVSS3/CVSS4 ticket details, retries failed tickets through a queue and produces statistics reports. _Python, SQLite, Docker_
- [**SQL Challenge**](https://github.com/sql-challenge): a gamified SQL learning platform that runs SQLite in the browser with `sql.js`. The frontend is Next.js/React; the backend uses Express, PostgreSQL and Firebase. _TypeScript, Next.js, Node.js, PostgreSQL_
- [**Homelab**](https://github.com/FacundesPedro/homelab): notes and scripts from my self-hosted setup, covering Proxmox, k3s, GPU passthrough, game streaming and other infrastructure experiments. _Shell, Docker, Kubernetes_

More experiments on GitHub: [go-auth](https://github.com/FacundesPedro/go-auth), [cstrike16-arm-docker](https://github.com/FacundesPedro/cstrike16-arm-docker).

---

## 🔎 Limits, gaps & roadmap

- **SOC Open-Source Platform**: the gaps against CrowdStrike and Tenable, dependency layers, hardware gates and backlog are in `GAP-ANALYSIS.md`; the capacity plan and 32 GB production target are in `REQUIREMENTS.md`. The pilot runs on one node with 10 vCPU / 16 GB / 150 GB. Wazuh is still rolling out, NDR capture only covers the k3s node interface (no TAP/SPAN), and DFIR-IRIS, DefectDojo, MISP/OpenCTI, Zeek/Suricata and Velociraptor are planned or gated on more RAM.
- **WordPress Recon Tool**: status and next steps are in [docs/NEXT_STEPS.md](https://github.com/FacundesPedro/Wordpress-Recon-Tool/blob/main/docs/NEXT_STEPS.md); module scope and known limits are in [docs/MODULES.md](https://github.com/FacundesPedro/Wordpress-Recon-Tool/blob/main/docs/MODULES.md); the security model is in [docs/SECURITY.md](https://github.com/FacundesPedro/Wordpress-Recon-Tool/blob/main/docs/SECURITY.md). Active and intrusive checks are opt-in, detection-only and require `--authorized`.
- **Tenable → GLPI Ticket Automation**: limitations are in `ARCHITECTURE.md`. The tool needs Tenable.io and GLPI API access, SQLite is single-user (one database per instance), and translations fall back to the original text if the external translator is unavailable. Troubleshooting steps are in `README.md`.
- **SQL Challenge**: the schema and pipeline review, including what is still open, is in [`sql-challenge-modelagem_de_dados/REVIEW.md`](https://github.com/sql-challenge/sql-challenge-modelagem_de_dados/blob/main/REVIEW.md). Friend endpoints are disabled for now; the code is kept for a future re-enable.

---

## 🛠️ Languages & Tools

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original-wordmark.svg" alt="Go" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kubernetes/kubernetes-plain-wordmark.svg" alt="Kubernetes/K3s" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="HTML5" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="CSS3" width="40" height="40"/>
</p>

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=FacundesPedro&show_icons=true&theme=dracula&hide_border=true" alt="GitHub Stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=FacundesPedro&layout=compact&langs_count=10&theme=dracula&hide_border=true&card_width=400" alt="Top Languages"/>
</p>

---

If you want to collaborate on security automation, SOC tooling or fullstack/DevOps work, send me a message.
