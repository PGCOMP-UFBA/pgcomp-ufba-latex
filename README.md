% ufbathesis - formato LaTeX p/ textos de trabalhos de conclusão do PGCOMP-UFBA

## Sobre

Este pacote é destinado à escrita de trabalhos de conclusão de curso, 
documentos de qualificação de mestrado e de doutorado, dissertações de mestrado e teses de doutorado 
da Universidade Federal da Bahia.

Este pacote tem como base o pacote 
[UFPEThesis](http://www.cin.ufpe.br/~paguso/ufpethesis/), criado por Paulo G. S. da Fonseca.
Modificado para o DMCC por Alírio Sá e Antonio Terceiro em 2010.
Adaptado para o PGCOMP por Christina von Flach em 2014.
Modificado por Alcemir Santos em 2016.
Correções feitas por Renato Araújo em 2018.
Criação do bsc-template por Nanda Lopes em 2021.

## Como usar

* Instale o [abnTeX2](http://code.google.com/p/abntex2/)
(também disponível no [CTAN](http://www.ctan.org/pkg/abntex2)).

* Baixe o pacote/clone o [projeto pgcomp-ufba no github](https://github.com/PGCOMP-UFBA/pgcomp-ufba-latex.git).

* Use `ufbathesis` como o `documentclass` do seu documento.

* Tente seguir um dos modelos o mais fielmente possível.

* Os templates em latex apresentam a estrutura para `msc` (dissertacao de mestrado), `phd` (tese de doutorado), `qual` (qualificacao de mestrado) e `prop` (qualificacao de doutorado).

* Em caso de dúvidas, examine o template (arquivo letex) e o código do `ufbathesis.cls`.

## Uso de Inteligência Artificial (Portaria CAPES nº 494/2026)

A Portaria CAPES nº 494, de 10 de dezembro de 2026 (DOU nº 234, de 14/12/2026, Seção 1)
estabelece diretrizes para o uso de sistemas de IA na pós-graduação stricto sensu.
O que afeta diretamente o texto do trabalho:

* **Declaração de uso de IA (art. 14)**: o uso de sistemas de IA na elaboração de dissertações,
  teses e demais trabalhos acadêmicos deve ser declarado no próprio trabalho, indicando os sistemas
  utilizados e a finalidade do uso. A classe oferece o ambiente `aideclaration` e o comando `\noaideclaration`,
  já incluídos em todos os templates.

  **A declaração é obrigatória e deve ficar na parte pós-textual, imediatamente antes das referências**
  (depois de `\backmatter` e antes de `\bibliography`). Nos documentos de pós-graduação (`qual`, `prop`,
  `msc`, `phd`) a classe gera **erro de compilação** se a declaração estiver ausente ou vier depois das
  referências; no TCC de graduação (`bsc`) gera apenas aviso. A declaração aparece no sumário.

  ```latex
  \backmatter

  % Houve uso de IA: um \aitool por sistema/ferramenta
  \begin{aideclaration}
    \aitool[Capítulos 1 a 3]{Nome da ferramenta (fornecedor, versão)}{Revisão ortográfica e gramatical.}
    \aitool{Nome da ferramenta (fornecedor, versão)}{Busca preliminar de referências, todas verificadas pelo autor.}
  \end{aideclaration}

  % ou, se não houve uso de IA:
  % \noaideclaration

  \bibliographystyle{abntex2-alf}
  \bibliography{biblio}
  ```

  O argumento opcional de `\aitool` indica as partes do trabalho em que a ferramenta foi usada.
  O título e os textos padrão saem em português ou inglês conforme a opção de idioma (`pt`/`en`) e
  podem ser alterados com `\renewcommand` em `\aideclarationintro`, `\aideclarationclosing` e `\noaideclarationtext`.

* **Todo sistema de IA conta (art. 11)**, não só IA generativa: inclusive IA embutida em corretores,
  tradutores, buscadores e ferramentas de análise de dados.

* **Autoria e verificação (arts. 30 e 31)**: sistemas de IA não podem ser indicados como autores ou coautores;
  referências, dados, códigos, imagens e traduções produzidos com IA devem ser verificados pelo autor.

* **Conteúdo oculto é vedado (art. 15)**: não insira no texto ou nos metadados do PDF texto invisível
  (na cor do fundo, em fonte minúscula, em camadas) nem instruções destinadas a manipular sistemas
  automatizados de avaliação. Os comandos de anotação `\advisor{}` e `\you{}` dos templates são visíveis
  e devem ser removidos da versão final.

* **Defesa oral (arts. 8 a 10)**: durante a apresentação e a arguição é vedado usar IA para formular respostas,
  ressalvados recursos de acessibilidade. A regra não se aplica a defesas realizadas em até 180 dias da entrada
  em vigor da Portaria (art. 41).
