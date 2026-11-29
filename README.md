<p align="center">
  <img src="docs/logo.png" alt="ReViva Health & Tech" width="420">
</p>

<h1 align="center">ReViva System</h1>

<p align="center">
  <b>Reabilitação fisioterapêutica em realidade virtual: o paciente joga, e o treino acontece sem ele perceber.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6000.3-black?logo=unity&logoColor=white" alt="Unity 6">
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Meta%20Quest-VR-0A84FF" alt="Meta Quest VR">
  <img src="https://img.shields.io/badge/Inspira%20Startup%20FECAP%202026-Vencedor-gold" alt="Vencedor Inspira Startup FECAP 2026">
</p>

> 🏆 **Vencedor do concurso Inspira Startup FECAP 2026**, categoria Programação de Jogos Digitais
> 🎮 **Exposto na Brazil Game Show (BGS) 2026**, no estande da FECAP

<p align="center">
  <img src="docs/escalada-cenario.png" alt="Cenário do modo Escalada" width="49%">
  <img src="docs/arremesso-alvos.png" alt="Modo Arremesso, na ilha" width="49%">
</p>

> ⚠️ **Atenção:** a versão final e estável do projeto está na branch [`Final`](../../tree/Final). Use essa branch para executar o jogo.

---

## Sobre o projeto

A fisioterapia pode ser longa e repetitiva, e isso afasta pacientes do tratamento. Em um estudo de 2025 no HU-UNIFAP, **43,5% dos pacientes analisados abandonaram o tratamento** (Reis et al., 2025). Além disso, medir a amplitude de movimento (goniometria) na fisioterapia tradicional pode levar de 10 a 30 minutos, o que dificulta o acompanhamento da evolução.

O **ReViva System** responde a esses problemas transformando exercícios em um jogo de realidade virtual. Os movimentos feitos dentro do jogo são os movimentos que o fisioterapeuta prescreveria, então o paciente se concentra em jogar e **treina sem perceber**. O sistema é inspirado principalmente na **terapia do espelho**, une gamificação, acompanhamento de movimentos em tempo real e adaptação às necessidades de cada paciente.

O jogo foi feito para ser usado **com o acompanhamento de um fisioterapeuta**, que controla toda a sessão por uma tela própria.

Os movimentos e mecânicas foram desenvolvidos a partir de dados e de conversas com fisioterapeutas, com inspiração em jogos de movimento como Kinect Sports e Wii Sports.

---

## Como funciona

O sistema tem **duas telas**, cada uma para um usuário:

| Tela | Quem usa | Onde aparece | Função |
|---|---|---|---|
| **Tela do paciente** | Paciente | Óculos de VR | Experiência imersiva e gamificada |
| **Tela do fisioterapeuta** | Profissional de saúde | PC | Painel de controle, configuração e acompanhamento da sessão |

### Painel do fisioterapeuta

Pelo PC, o profissional vê o jogo e configura a sessão para deixá-la acessível e segura para cada paciente:

- **Dificuldade:** Leve, Regular ou Intenso (com modo avançado de ajustes manuais)
- **Alcance:** ajuste do alcance máximo e opção de usar metade do alcance
- **Calibragem** dos movimentos do paciente antes de iniciar
- **Desempenho do movimento** em tempo real, com o ângulo de cada braço (direito e esquerdo)
- **Controle da sessão:** parar tratamento, terminar sessão e desativar o esforço duplo
- **Séries e repetições** e distância/quantidade de alvos (no arremesso)

<p align="center">
  <img src="docs/escalada-painel.png" alt="Painel do fisioterapeuta na Escalada" width="49%">
  <img src="docs/arremesso-painel.png" alt="Painel do fisioterapeuta no Arremesso" width="49%">
</p>

### Calibração e medição

O jogo faz uma calibração com o braço relaxado e depois levantado ao máximo, e mede o **ângulo de cada braço em graus**. Ele também calcula o **máximo recorrente**: o ângulo que o paciente consegue repetir de verdade, ignorando picos isolados. A posição das mãos é medida em relação à cabeça, então andar pelo cenário não altera o resultado.

---

## Modos de jogo

### Escalada
O paciente é inserido em um ambiente natural e vertical, com montanhas, vegetação e uma parede de pedra com pontos de apoio. A mecânica usa movimentos de **agarrar, alcançar e escalar**, transformando os movimentos de reabilitação em ações no ambiente virtual.

### Arremesso
O paciente está em uma ilha no meio do oceano e arremessa bolas em alvos. A mecânica usa movimentos de **lançamento** para exercitar os membros superiores, com um desafio ajustado ao paciente, o que é recompensador e ajuda na recuperação dos movimentos.

<p align="center">
  <img src="docs/arremesso-ilha.png" alt="Cenário da ilha" width="49%">
  <img src="docs/selecao-escalada.png" alt="Tela de seleção de exercício" width="49%">
</p>

O visual segue o estilo **low poly**, com inspiração em Firewatch, The Witness e Abzû.

---

## Validação

**Com fisioterapeuta:** o projeto foi validado com o fisioterapeuta parceiro **Rodrigo Ferreira Teles**, especialista em Ortopedia, Traumatologia e Biomecânica.

**Na Brazil Game Show 2026:** o jogo foi testado pelo público e uma pesquisa reuniu **252 respostas**:

- **77,6%** disseram que adeririam ao tratamento ReViva (18,8% talvez, 3,6% não)
- A grande maioria deu **nota 5** para a experiência

---

## Tecnologias

- **Unity 6** (6000.3.6f1) com Universal Render Pipeline
- **C#**
- **XR Interaction Toolkit 3.3.2**, **OpenXR** e plugin **Oculus** para **Meta Quest**
- **Input System**, **Animation Rigging** (IK de braços e pés) e **Post Processing**
- **Blender** (modelagem 3D), **Photoshop**, **Illustrator** e **Canva** (arte e identidade visual)
- **Git e GitHub** para versionamento

> Usamos IA (Claude) de forma responsável como apoio na programação.

---

## Como executar

### Requisitos

- Unity **6000.3.6f1** (instale pelo Unity Hub)
- Óculos de VR compatível (Meta Quest) e PC para a tela do fisioterapeuta

### Passo a passo

```bash
# 1. Clone a branch Final
git clone -b Final https://github.com/guiguifecap/Reviva-PTI.git
```

2. No **Unity Hub**, clique em **Add** e selecione a pasta `ReViva` (a raiz do projeto Unity).
3. Abra a cena `Assets/1 SCENES/Menu.unity`.
4. Conecte os óculos de VR e aperte **Play**.

### Estrutura do projeto

```text
ReViva/Assets/
├── 1 SCENES/    # Menu, MenuEscolha, Minigame1 (Escalada), Minigame2 (Arremesso)
├── 2 SCRIPTS/   # Código em C#: calibração, goniometria, IK, minigames, menus
├── 3 Prefabs/
├── 4 VOLUME/
└── 5 SONS/
```

---

## Equipe RevivaVR

A **RevivaVR** (ReViva Health & Tech) foi fundada por cinco estudantes de Programação de Jogos Digitais da FECAP.

| Nome | Função |
|---|---|
| **Guilherme Rodrigues Nascimento** | Programador e Desenvolvedor |
| **Lorenzo Rosa** | Programador e Artista 3D |
| **Rafael Zampolli** | Game Designer e Diretor Criativo |
| **Pedro Detz** | Diretor de Arte e Áudio |
| **Vitor Eduardo Borges** | Game Designer |

---

## Contato

- Instagram: [@revivavr](https://instagram.com/revivavr)
- YouTube: @ReVivaSystem
- E-mail: revivavr@gmail.com

**Guilherme Rodrigues Nascimento**, Desenvolvedor de Jogos e Realidade Virtual (Unity e C#)
[LinkedIn](https://linkedin.com/in/guilherme-rodrigues-nascimento) · [GitHub](https://github.com/guiguifecap) · guinasc01@gmail.com

---

## Licença

[Defina a licença do projeto, por exemplo MIT, ou "Todos os direitos reservados".]

---

### Referências

- Reis et al. (2025). Anais do Congresso Brasileiro e Internacional da ABRAFITO, UFTM.
- Cerebral Palsy Alliance. Range of Motion Assessment.
