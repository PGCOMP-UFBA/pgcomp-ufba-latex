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

## Referências e citações (ABNT)

O estilo bibliográfico (`abntex2-alf.bst` e `abntex2cite.sty`, baseados no abnTeX2 v1.9.2) foi ajustado
às normas vigentes **ABNT NBR 6023:2025** (referências), **NBR 10520:2023** (citações) e **NBR 14724** (título da seção):

* **Citações sem caixa alta**: `\cite{...}` gera *(Silva; Souza, 2020)*, e não mais *(SILVA; SOUZA, 2020)*.
  `\citeonline{...}` continua gerando *Silva e Souza (2020)*.
* **URLs sem `< >`** e com quebra de linha: *Disponível em: https://... Acesso em: ...*
* **Novo campo `doi`**, impresso como *DOI: 10.xxxx/...* antes de *Disponível em:*.
* **Caixa alta correta para letras acentuadas** na lista de referências (ÁVILA, SIMPÓSIO, COMPUTAÇÃO).
* Título da seção **REFERÊNCIAS** (ou **REFERENCES** com a opção `en`), com as referências **alinhadas somente
  à margem esquerda**.

### Dicas para o arquivo `.bib`

```bibtex
@article{santos2021,
  author  = {Ana Santos and Pedro Lima},
  title   = {Detecção de falhas com {IA}},
  journal = {Revista Brasileira de Computação Aplicada},
  address = {Passo Fundo}, volume = {13}, number = {2}, pages = {45--60},
  month   = may, year = {2021},
  doi     = {10.5335/rbca.v13i2.12345},
  url     = {https://seer.upf.br/index.php/rbca/article/view/12345},
  urlaccessdate = {10 jan. 2025}
}

@inproceedings{oliveira2019,
  author = {Rafael Oliveira},
  title  = {Testes automatizados},
  organization = {Simpósio Brasileiro de Engenharia de Software},
  conference-number = {33}, conference-year = {2019}, conference-location = {Salvador},
  booktitle = {Anais [...]},
  address = {Porto Alegre}, publisher = {SBC}, year = {2019}, pages = {100--109}
}

@phdthesis{pereira2018,
  author = {Fernanda Pereira},
  title  = {Modelos de linguagem para o português},
  type   = {Doutorado em Ciência da Computação},
  school = {Universidade Federal da Bahia}, address = {Salvador}, year = {2018}
}

@misc{ibge2024,
  author = {{Instituto Brasileiro de Geografia e Estatística}},
  title  = {Censo demográfico 2022}, year = {2024},
  url = {https://www.ibge.gov.br/censo}, urlaccessdate = {5 mar. 2025}
}
```

* **Siglas no título**: proteja com chaves (`{IA}`, `{DOI}`, `{UFBA}`); sem elas, o estilo as converte para minúsculas.
* **`doi`**: informe só o identificador (`10.xxxx/...`), sem `https://doi.org/`.
* **Eventos**: use `organization` (nome do evento) com `conference-number`, `conference-year` e
  `conference-location` para obter *In: SIMPÓSIO ..., 33., 2019, Salvador. Anais [...]*.
* **Teses e dissertações**: em `type`, escreva só o grau e a área (`Doutorado em Ciência da Computação`);
  o estilo gera *Tese (Doutorado em ...)* ou *Dissertação (Mestrado em ...)*.
* **Entidade como autor**: escreva o nome em caixa normal, entre chaves duplas. A lista de referências o
  coloca em caixa alta automaticamente, e a citação sai como *(Instituto Brasileiro de Geografia e Estatística, 2024)*.
* **Ordenação**: o BibTeX ordena letras acentuadas em UTF-8 depois do Z. Para ordenar corretamente um sobrenome
  que começa com acento, escreva a inicial com comando LaTeX: `author = {Carlos {\'A}vila}`.
* Não use comentários `%` dentro das entradas do `.bib`: o BibTeX não os reconhece.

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
