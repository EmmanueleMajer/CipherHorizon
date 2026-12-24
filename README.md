<div align="center">

# ◇ CIPHER HORIZON
### The Elliptic Frontier

**Criptografia interativa · Curvas elípticas · Aprendizagem baseada em desafios**

![Status](https://img.shields.io/badge/status-educacional-137c80?style=flat-square)
![Web](https://img.shields.io/badge/web-HTML%20%7C%20CSS%20%7C%20JavaScript-26374a?style=flat-square)
![Scope](https://img.shields.io/badge/escopo-demonstra%C3%A7%C3%A3o-f0ad4e?style=flat-square)

[Português](#português) · [English](#english) · [Pesquisa e preservação](research/README.md)

</div>

---

## Português

### Sobre o projeto

O **CipherHorizon** é um laboratório educacional de criptografia em forma de quiz e minigame. A narrativa conduz o participante pelos setores da fictícia Rede Umbral, da cifra clássica aos conceitos de criptografia de chave pública, curvas elípticas, assinaturas digitais e computação paralela.

O objetivo é tornar conceitos abstratos mais acessíveis por meio de visualização, experimentação com dados fictícios e perguntas de consolidação. O jogo não é uma biblioteca criptográfica, carteira digital, ferramenta de recuperação de chaves ou benchmark científico de hardware.

### Jornada: nove setores

| Setor | Nome | Aprendizagem |
|:---:|---|---|
| 01 | A Torre de César | Cifras clássicas, transformação e limitações |
| 02 | A Câmara Simétrica | Conceito de chave compartilhada e limites de exemplos simples |
| 03 | O Cofre de Dois Cadeados | Distinção entre criptografia simétrica e chave pública por analogia |
| 04 | O Observatório de Curvas | Visualização de curvas elípticas em contexto didático |
| 05 | secp256k1 e o Gerador | Fundamentos de operações em curvas elípticas |
| 06 | O Abismo Discreto | Intuição do problema do logaritmo discreto e conceitos de paralelismo |
| 07 | Chaves do Livro-Razão | Distinção entre chaves públicas e privadas |
| 08 | A Assinatura Final | Conceitos de autenticação, assinatura e comunicação ponta a ponta |
| 09 | O Pipeline Geométrico | Visão conceitual de computação paralela em criptografia |

Os setores são liberados por progressão. O código contém atividades interativas, quizzes com pontuação, experiência (XP), conquistas, diário, questionário de feedback, retomada de sessão e painel administrativo demonstrativo.

### Como experimentar

**Sem instalação de framework.** Baixe o ZIP do repositório, extraia em uma pasta e abra `index.html` em um navegador moderno, como Chrome ou Chromium. Use exclusivamente informações inventadas. A disponibilidade de fontes externas e de recursos do navegador varia com conexão, versão e política local.

Se preferir servir a página localmente, com Python 3 instalado, execute dentro da pasta extraída:

```bash
python -m http.server 8765 --bind 127.0.0.1
```

Abra [http://127.0.0.1:8765](http://127.0.0.1:8765/) no próprio computador. Encerre o servidor com Ctrl+C. Não exponha o servidor na rede. Caso a porta já esteja ocupada, escolha outra porta local livre.

**GitHub Pages:** publicação e URL ativa ainda não foram verificadas; a execução local não depende dessa publicação.

### Arquitetura e escopo

```text
CipherHorizon/
├── index.html           # Interface, conteúdo, estilos e lógica do minigame
├── README.md            # Documentação em português e inglês
├── research/
│   └── README.md        # Protocolo de documentação e preservação
└── .gitignore           # Exclusões de arquivos locais
```

Aplicação estática, com HTML, CSS e JavaScript no navegador, sem backend identificado no código público analisado. A progressão e o questionário usam armazenamento local (`localStorage`). O documento requisita fontes do Google Fonts; não se assume que todo recurso visual é estritamente offline.

### Limitações, privacidade e responsabilidade

- **Ambiente educacional:** use somente personagens, mensagens, chaves e dados fictícios; nunca informe credenciais, segredos, dados de aluno, carteiras ou ativos reais.
- **Administração:** o painel e suas verificações locais não constituem autenticação ou autorização segura para produção. Dados e estado local podem ser alterados pelo usuário do navegador.
- **Privacidade:** o jogo solicita campos de identificação e feedback e guarda informações no navegador. Não utilizar dados pessoais reais; em computador compartilhado, use um perfil de teste separado. Não compartilhe exportações que contenham informações privadas.
- **Criptografia:** demonstrações, analogias e resultados didáticos não equivalem a algoritmos auditados, interoperabilidade, conformidade criptográfica ou segurança de produção.
- **CUDA:** as visualizações têm caráter conceitual/simulado. Não há evidência neste repositório público de execução de kernel CUDA em GPU real ou de benchmark reproduzível. Não atribuir métricas do jogo a capacidade computacional observada.
- **Validação:** não foi realizada auditoria independente, teste de segurança, revisão científica ou certificação. O projeto visa ensino responsável e não uso operacional.

### Referências de estudo

- [NIST — Digital Signature Standard (FIPS 186-5)](https://csrc.nist.gov/pubs/fips/186-5/final) — conceitos de assinatura.
- [SECG — SEC 2, versão 2.0](https://secg.org/sec2-v2.pdf) — referência de parâmetros de curvas elípticas.
- [NIST — Secure Hash Standard (FIPS 180-4)](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — funções de hash e integridade.
- [NVIDIA — CUDA](https://developer.nvidia.com/cuda) — plataforma e modelo conceitual de computação GPU.

Estas referências não demonstram conformidade do jogo com padrões, execução real de computação GPU nem endosso institucional.

### Pesquisa e preservação

A trilha de pesquisa está organizada em [research/README.md](research/README.md). [Publicação indicada pelo mantenedor no Issuu](https://issuu.com/emmanuelemajer/docs/emmanuele_majer-artigo_cient_fico). O PDF recebido para análise declara o título **Arquitetura Unificada de Fluxo Geométrico para Computação de Curvas Elípticas em GPU utilizando CUDA**, autoria de Emmanuele F. Doglioni Majer e data de 04.07.2026 (data declarada no documento, não de publicação independentemente confirmada). A proposta descreve arquitetura modular de computação matemática em GPU; os resultados e limites reportados no próprio texto não constituem validação independente nem benchmark do minigame. DOI, versão oficial, SHA-256 do original e evidência temporal permanecem pendentes. Um hash calculado agora não prova existência em data histórica nem autoria.

Não atribuir licença a material ou documentos de terceiros. Consultar o mantenedor antes de redistribuir o conteúdo; a visibilidade pública do código não presume autorização geral para qualquer uso.

---

## English

**CipherHorizon — The Elliptic Frontier** is a browser-based educational game and quiz introducing cryptography through nine fictional sectors. It covers classical ciphers, shared and public-key concepts, elliptic curves, signatures and conceptual parallel computing. It features interactive activities, quizzes, XP, achievements, a learning diary and feedback.

Open `index.html` in a modern browser, or use the localhost server command above. Use invented personal information and fictional demonstration data only.

**Educational prototype, not production cryptography.** The CUDA visualizations are conceptual/simulated, not verified GPU benchmarks. Local administration is not secure authentication; progression and feedback use browser storage. Never enter real secrets, credentials, personal information or wallet keys. Independent security or scientific validation has not been performed.

[Primary references](#referências-de-estudo) · [Research provenance](research/README.md)

