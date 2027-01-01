[biosite_readme.md](https://github.com/user-attachments/files/37084590/biosite_readme.md)
<div align="center">

```text
   ___   _   _ _____ _____ _____ ____   ____        _____  ________      __
  / _ \ | \ | |_   _/ ____|_   _/ __ \ / __ \      |  __ \|  ____\ \    / /
 / /_\ \|  \| | | || (___   | || |  | | |  | |     | |  | | |__   \ \  / / 
 |  _  || . ` | | | \___ \  | || |  | | |  | |     | |  | |  __|   \ \/ /  
 | | | || |\  |_| |_ ____) |_| || |__| | |__| |____| |__| | |____   \  /   
 \_| |_/\_| \_/\___/|_____/ \___/\____/ \____/_____|_____/|______|   \/    
```

### 🌐 Portfólio Pessoal & Hub do Ecossistema de IA Local

<p>
  <a href="https://anisiojunior77.github.io/Biosite/">
    <img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-E4002B?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"/>
  </a>
  <a href="https://homelab.tail0f9eb5.ts.net/ia">
    <img src="https://img.shields.io/badge/Anisio_AI-Online-161616?style=for-the-badge&logo=openai&logoColor=FF3355" alt="Anisio AI"/>
  </a>
  <a href="https://homelab.tail0f9eb5.ts.net/">
    <img src="https://img.shields.io/badge/Segundo_Cérebro-Brain-161616?style=for-the-badge&logo=obsidian&logoColor=FF3355" alt="Brain"/>
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Ubuntu_Server-26.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu Server"/>
  <img src="https://img.shields.io/badge/Tailscale-Funnel-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale"/>
  <img src="https://img.shields.io/badge/Ollama-qwen3.5:2b-0A0A0A?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/>
</p>

---

*Unindo software, hardware, eletrônica e inteligência artificial rodando em servidor doméstico.*

</div>

## ✨ Sobre o Projeto

O **Biosite** é o meu portfólio pessoal e ponto de entrada central para todo o meu ecossistema digital. Desenvolvido com foco em performance, identidade visual minimalista (**Minimal Dark Carmesim** — `#0A0A0A`, `#161616`, `#E4002B`) e navegação unificada via menu hambúrguer, ele conecta meu trabalho acadêmico e profissional diretamente aos meus serviços auto-hospedados em um **Homelab Linux**.

---

## 🏗️ Arquitetura do Ecossistema

O site estático fica hospedado no **GitHub Pages**, enquanto o menu de navegação integra perfeitamente as aplicações dinâmicas que rodam no meu servidor doméstico (**Ubuntu Server 26.04.1 LTS**), expostas de forma segura via **Tailscale Funnel**.

```mermaid
flowchart LR
    User(("👤 Visitante")) -->|"HTTPS"| GHPages["🌐 GitHub Pages\n(Biosite - Portfólio)"]
    GHPages -->|"Menu Hambúrguer"| Funnel["🔒 Tailscale Funnel\nhomelab.tail0f9eb5.ts.net"]
    
    subgraph Homelab ["🖥️ Homelab (Ubuntu Server 26.04.1 LTS)"]
        direction TB
        Funnel -->|"Proxy :8080"| Brain["🧠 brain.py\n(Python + SQLite)"]
        Brain -->|"/"| Notes["📚 Segundo Cérebro\n(Notas & Grafo)"]
        Brain -->|"/ia"| AI["🤖 Anisio AI\n(Chat Local)"]
        AI -->|"API :11434"| Ollama["🦙 Ollama\n(qwen3.5:2b)"]
    end

    style GHPages fill:#161616,stroke:#E4002B,stroke-width:2px,color:#fff
    style Funnel fill:#161616,stroke:#2ECC71,stroke-width:2px,color:#fff
    style Homelab fill:#0A0A0A,stroke:#2A2A2A,stroke-width:2px,color:#fff
    style Brain fill:#161616,stroke:#FF3355,stroke-width:1px,color:#fff
    style Ollama fill:#161616,stroke:#FF3355,stroke-width:1px,color:#fff
```

---

## 📂 Estrutura do Repositório

```text
Biosite/
├── assets/
│   ├── favicon.png        # Ícone da aba do navegador
│   ├── foto-anisio.jpg    # Foto principal da seção Hero
│   ├── logo-ifmg.jpg      # Logo Engenharia da Computação - IFMG
│   ├── logo-lumak.jpg     # Logo Lumak Balanças
│   └── logo-raizen.jpg    # Logo Raízen
├── index.html             # Estrutura semântica, menu hambúrguer e seções
├── style.css              # Design system (Minimal Dark Carmesim) e responsividade
└── README.md              # Documentação do projeto
```

---

## 🚀 Projetos em Destaque no Portfólio

| Projeto | Descrição | Stack | Link |
| :--- | :--- | :--- | :---: |
| **lumak-caixa** | Sistema de caixa (PDV) com leitor de código de barras e fechamento de caixa. | `React` `Node.js` `SQLite` | [Repositório](https://github.com/anisiojunior77/lumak-caixa) |
| **Nexora** | Loja virtual full stack com catálogo, busca, autenticação JWT e carrinho. | `React` `Node.js` `SQLite` | [Repositório](https://github.com/anisiojunior77/Nexora) |
| **JarvisFace** | Interface Android para assistente de voz com rosto animado e IA local. | `Kotlin` `JS` `Ollama` | [Repositório](https://github.com/anisiojunior77/JarvisFace) |
| **cronometro_estudos** | App para cronometrar estudos por matéria com histórico e estatísticas. | `Flutter` `Dart` | [Repositório](https://github.com/anisiojunior77/cronometro_estudos) |
| **ProjetoX** | Jogo 2D em equipe com mecânica de combate contra boss. | `Godot 4` `GDScript` | [Repositório](https://github.com/anisiojunior77/ProjetoX) |

> Além dos projetos principais, o portfólio também lista meus repositórios de estudo da graduação: [Java e POO](https://github.com/anisiojunior77/Java.Repositorio), [Exercícios em C](https://github.com/anisiojunior77/ProjetosC) e [Lógica em Visualg](https://github.com/anisiojunior77/Visualg).

---

## 🎨 Identidade Visual (Design System)

A interface segue uma paleta escura de alto contraste com detalhes em vermelho vibrante:

| Cor | Hex | Uso |
| :--- | :---: | :--- |
| ![#0A0A0A](https://via.placeholder.com/15/0A0A0A/000000?text=+) **Preto Profundo** | `#0A0A0A` | Fundo principal |
| ![#161616](https://via.placeholder.com/15/161616/000000?text=+) **Cinza Carvão** | `#161616` | Cards, cabeçalho e menu dropdown |
| ![#E4002B](https://via.placeholder.com/15/E4002B/000000?text=+) **Vermelho Carmesim** | `#E4002B` | Botões, bordas e destaques |
| ![#FF3355](https://via.placeholder.com/15/FF3355/000000?text=+) **Vermelho Claro** | `#FF3355` | Hover, links ativos e tags |
| ![#A6A6A6](https://via.placeholder.com/15/A6A6A6/000000?text=+) **Cinza Secundário** | `#A6A6A6` | Textos de apoio e descrições |

**Tipografia:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) (`400`, `500`, `700`).

---

## 🛠️ Como Executar Localmente

```bash
# 1. Clone o repositório
git clone https://github.com/anisiojunior77/Biosite.git

# 2. Entre na pasta do projeto
cd Biosite

# 3. Abra o arquivo index.html no navegador
# (ou utilize a extensão Live Server no VS Code)
```

---

## 🎓 Jornada & Contato

- **Formação:** Engenharia da Computação — **IFMG** (2026 – Atual)
- **Atuação Atual:** Técnico em Eletrônica · Tecnologia — **[Lumak Balanças](https://lumakbalancas.com)** (2024 – Atual)
- **Experiência Anterior:** Jovem Aprendiz · Técnico em Eletromecânica — **Raízen** (2025 – 2026)

<div align="center">

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-anisiojunior77-161616?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anisiojunior77)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anisio_Junior-E4002B?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anisio-junior-a02aaa3b9/)
[![Email](https://img.shields.io/badge/Email-anisiojunior077@icloud.com-161616?style=for-the-badge&logo=apple&logoColor=white)](mailto:anisiojunior077@icloud.com)

<br/>

*Feito com 💻, ☕ e eletrônica por **Anisio Junior**.*

</div>
