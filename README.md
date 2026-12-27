<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cabecalho-escuro.svg">
  <img src="assets/cabecalho-claro.svg" alt="Rodrigo Abreu" width="100%">
</picture>

Estudo Engenharia Informática na Universidade da Madeira, onde estou no 2.º ano. Aprendo sobretudo a construir: quando uma ideia me interessa, faço uma versão que as pessoas possam abrir e usar.

Os meus projetos passam por apps web, jogos e pequenas ferramentas. Agora estou a aprofundar 3D no browser, bases de dados e a integração de inteligência artificial em produtos.

[rodrigoabreu970@gmail.com](mailto:rodrigoabreu970@gmail.com) · Madeira, Portugal

## Projetos pessoais

<a href="https://rodrigoabreu970.github.io/ferro/"><img src="assets/ferro.jpg" alt="Ferro: treino e nutrição, com exercícios em 3D" width="100%"></a>

### Ferro

Quem treina sem acompanhamento nem sempre sabe se está a executar bem um movimento. A Ferro mostra-o em 3D, com os músculos em destaque, e junta o plano, os registos e a alimentação.

- 128 exercícios animados, com técnica e erros a evitar
- Planos de treino, registo de séries, metas de nutrição e histórico
- Funciona com conta ou só no browser, e abre sem internet depois da primeira visita

**[Abrir a app](https://rodrigoabreu970.github.io/ferro/)** · [Ver o código](https://github.com/rodrigoabreu970/ferro) · JavaScript, Three.js, Supabase

<details>
<summary>Desafio técnico e funcionalidades Beta</summary>

**Desafio:** animar 128 exercícios sem gravar uma animação para cada um. Cada movimento é descrito pela posição inicial e final, e a cinemática inversa calcula os braços e as pernas pelo meio.

**Beta:** o treinador com IA, a criação de planos a partir de texto e a análise de refeições dependem de uma API externa que ainda não está ativa na versão pública. O resto da app funciona sem elas.

</details>

<br>

<a href="https://corpo-3d.netlify.app"><img src="assets/corpo-3d.jpg" alt="Corpo 3D: tatuagens num corpo parecido com o teu" width="100%"></a>

### Corpo 3D

Uma tatuagem é difícil de imaginar no papel. Esta app coloca a imagem num corpo em 3D, que se pode rodar e ajustar até ficar parecido com o da pessoa.

- Corpo inteiro ou 15 zonas em separado, com medidas em centímetros
- Até 16 imagens coladas à pele, com posição, tamanho e rotação ajustáveis
- 10 ambientes de luz e 12 tons de pele

**[Abrir a app](https://corpo-3d.netlify.app)** · Código privado · JavaScript, Three.js, MediaPipe, Vite, Playwright

<details>
<summary>Desafio técnico e funcionalidades Beta</summary>

**Desafio:** estimar as proporções do corpo a partir de fotografias sem as enviar para um servidor. As medidas são calculadas no próprio browser. O resultado é uma estimativa visual, não uma medição.

**Beta:** a análise das fotografias com IA é opcional, depende de uma API externa e ainda não está aberta ao público.

</details>

<br>

<a href="https://rodrigoabreu970.github.io/moreia/"><img src="assets/moreia.jpg" alt="Moreia: jogo de arena para o browser" width="100%"></a>

### Moreia

Um jogo inspirado no género slither.io, em que não basta esperar que os outros batam: também se pode morder caudas, apertar as rivais num laço e escolher mutações.

- Modos livre, sobrevivência e 3 minutos
- Editor de moreias, missões, recordes e estatísticas
- Oito músicas originais, tocadas por um sintetizador próprio

**[Jogar](https://rodrigoabreu970.github.io/moreia/)** · [Ver o código](https://github.com/rodrigoabreu970/moreia) · JavaScript, Canvas, WebGL 2, Web Audio

<details>
<summary>Desafio técnico</summary>

**Desafio:** ter água, luz e sombras sem perder fluidez. O jogo desenha o fundo e os seres em Canvas e junta tudo na placa gráfica, com WebGL 2. Em máquinas lentas passa a um desenho mais simples.

</details>

<br>

<a href="https://rodrigoabreu970.github.io/madeira-tourist-guide/"><img src="assets/madeira.jpg" alt="Madeira Tourist Guide: roteiros por dia, em cinco línguas" width="100%"></a>

### Madeira Tourist Guide

A informação para visitar a ilha está espalhada por muitos sites. O guia junta-a num roteiro ajustado aos dias, à zona, ao transporte e aos interesses de cada pessoa. Está em desenvolvimento, em conjunto com o [Luís Diogo](https://github.com/luisdiogo15).

- Roteiro automático ou montado à mão
- Levadas, autocarros e reservas, com ligação às fontes oficiais
- Português, inglês, alemão, francês e polaco

**[Abrir o guia](https://rodrigoabreu970.github.io/madeira-tourist-guide/)** · [Ver o código](https://github.com/rodrigoabreu970/madeira-tourist-guide) · JavaScript, HTML, CSS

<details>
<summary>Desafio técnico</summary>

**Desafio:** não sugerir um local num dia em que está fechado. O gerador cruza a data de cada dia da viagem com os dias de abertura e com o acesso, com ou sem carro.

</details>

<br>

### RobRun 4x3

Script para Windows que põe o ecrã em 4:3 quando o jogo ROB RUN abre e repõe a resolução quando fecha. A mudança vale só para a sessão, por isso um reinício resolve sempre qualquer falha.

[Ver o código](https://github.com/rodrigoabreu970/robrun-4x3) · PowerShell, API do Windows

## Projetos da universidade

- **Gestão de clínica pediátrica** (código privado): aplicação web com base de dados, feita em grupo. Fiz a gestão de unidades e a inserção de valores.<br>PHP, MySQL, Docker
- **[SuperEDA](https://github.com/luisdiogo15/EDA_Projeto2_SuperEDA)**: simulador de supermercado com listas ligadas e árvores de pesquisa binária, feito em grupo. Fiquei com a leitura dos dados, a inicialização, a gravação e o carregamento.<br>C++
- **[EDA FC](https://github.com/luisdiogo15/EDA_Cpp)**: simulador de uma época de futebol, feito em grupo. Fiquei com a simulação das jornadas e a integração dos módulos.<br>C++
- **[ZigZag](https://github.com/rodrigoabreu970/projeto-greefoot)**: jogo em Greenfoot, para a cadeira de Programação Orientada por Objetos.<br>Java

## Competências técnicas

| Área | O que já usei em projetos |
|---|---|
| **Linguagens** | JavaScript, HTML, CSS, C++, Java, PHP, SQL, PowerShell |
| **Web e gráficos** | Three.js, Canvas, WebGL |
| **Dados** | MySQL, Supabase (PostgreSQL) |
| **Ferramentas** | Git, GitHub, Docker, Vite |

A aprofundar: programação orientada a objetos, integração de APIs de IA e automação.

## Formação

| Período | Curso |
|---|---|
| 2025 – presente | **Licenciatura em Engenharia Informática**, Universidade da Madeira |
| 2022 – 2025 | **Ensino Secundário, Ciências e Tecnologias**, Liceu Jaime Moniz |

## Experiência profissional

| Período | Função |
|---|---|
| Out. – nov. 2026 | **Rececionista**, Grupo Auto Crescente |
| Jun. 2024 – dez. 2026 | **Estafeta**, Pizza Moments |

Línguas: português (materna) e inglês (fluente).
