# IA Verifica — Nem tudo é verdade

Projeto final da disciplina de Introdução a Algoritmos/Programação, desenvolvido com Python e Pygame.

## Integrantes do grupo

- Davi Hermidas Lage Brandão
- Emanuelly Oliveira Arruda Cabral
- Guilherme Azevedo Mello
- Perciliana Rosa Adalgiza Batista Rodrigues

## Estrutura do projeto

- `main.py`: ponto de entrada da aplicação.
- `src/`: código-fonte principal do jogo (`config.py`, `dados.py`, `funcoes.py`, `jogo.py` e `sprites.py`).
- `assets/`: imagens, fontes e sons.
- `data/`: arquivos persistentes e base de casos (`casos.txt` e `recorde.txt`).
- `tests/`: testes unitários com `pytest` (`test_logica.py`).
- `docs/`: documentação do projeto, incluindo proposta inicial.

## Descrição do jogo

> **IA Verifica — Nem tudo é verdade** é um simulador educacional de checagem e curadoria editorial. O jogador assume o papel de editor-chefe de uma redação digital e precisa analisar notícias, postagens e conteúdos gerados ou manipulados por Inteligência Artificial antes que o cronômetro acabe, decidindo entre **aprovar** ou **rejeitar** cada caso.

## Objetivo do jogador

> Concluir as 3 rodadas do expediente editorial analisando todos os casos corretamente, acumulando a maior pontuação possível e mantendo os três indicadores da redação (**Credibilidade**, **Moral** e **Produtividade**) acima de zero.

## Regras do jogo

- A partida possui **3 rodadas**, com **3 casos** por rodada.
- Cada caso apresenta uma categoria, um trecho de texto e um tempo limite para decisão.
- Decidir corretamente (**Aprovar** conteúdo íntegro ou **Rejeitar** conteúdo com desinformação, viés ou violação de privacidade) aumenta a pontuação.
- Decidir incorretamente reduz o indicador associado ao caso (**Credibilidade** ou **Moral**).
- Deixar o tempo de um caso chegar a zero penaliza o indicador de **Produtividade**.
- Se qualquer um dos três indicadores (**Credibilidade**, **Moral** ou **Produtividade**) chegar a zero, a redação é encerrada e a partida termina em **derrota**.
- Ao concluir as 3 rodadas com todos os indicadores positivos, o jogador vence e sua pontuação máxima é salva em `data/recorde.txt`.

## Controles

- **Mouse (clique esquerdo):** navegar entre Menu Inicial e Instruções.
- **Tecla `A`:** atalho para **APROVAR** o caso atual.
- **Tecla `R`:** atalho para **REJEITAR** o caso atual.
- **Tecla `R` (nas telas de Vitória/Derrota):** reiniciar a partida.
- **Tecla `M` (nas telas de Vitória/Derrota):** voltar ao Menu Inicial.

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone [https://github.com/Manu-olliver/IntroAlgs_pygame.git](https://github.com/Manu-olliver/IntroAlgs_pygame.git)
cd IntroAlgs_pygame
pip install -r requirements.txt
python main.py, principalmente regras do jogo.
- Registrem decisões técnicas no README do grupo ao longo do desenvolvimento.
