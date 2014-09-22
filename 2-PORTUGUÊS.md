capm
====

`capm` é um pacote para o [R](http://www.r-project.org/), um software de código aberto para computação estatística y gráfica.


`capm` faz referência às siglas em inglés de Manejo Poblacional de Animaiss de Companhia (Companion Animal Population Management). É uma iniciativa para guiar y automatizar análises quantitativas que dão suporte ao manejo populacional de animais de companhia.

A versão actual oferece funções que permitem implementar o seguinte fluxo de trabalho:

1. Seleção de unidades amostrais para desenhos amostrais (piloto/final) simples y complexos.
2. Mapeamento de unidades primárias de amostragem a serem visitadas (desenhos complexos).
3. Cálculo do tamanho e composição amostral (desenhos complexos).
4. Repetição dos passos 1 e 2 para a amostra final, se começou-se com uma amostra piloto.
5. Estimação de características demográficas (totais, proporções, médias y razões).
6. Construção de pirâmides populacionais, condicionadas pelo sexo, a idade e outra variável categórica como o estado reprodutivo.
7. Avaliação dos efeitos produzidos por intervenções de manejo populacional, por meio de modelagem matemática.
8. Priorização das intervenções de acordo com o efeito que produzem, por meio de análises de sensibilidade.  

O fluxo de trabalho atual foca-se principalmente nas populações de cães mas também serve para populações de gatos. Versões futuras provavelmente incluirão funções focadas em particularidades de populações de gatos.  

Para instalar a versão em desenvolvimento, execute `install_github('capm', 'oswaldosantos')` no (idealmente) RStudio. O pacote `devtools` deve ser carregado previamente.

Para instalar a versão de produção, execute `install.packages('capm')` na consola do R (idealmente no RStudio).

Se você encontrar quaisquer erros ou tiver sugestões para melhorar ou incluir funcionalidade no `capm`, será um prazer sabé-lo. Por favor entre em contato para entender melhor suas necessidades.

**Versão em desenvolvimento atual:** 0.5

**Versão de produção atual:** 0.5

***
[Página do pacote](http://oswaldosantos.github.io/capm/)  
[2.1 Guia rápido](https://github.com/oswaldosantos/capm/wiki/2.1-Guia-rápido)  
[2.2 Livro](https://github.com/oswaldosantos/capm/wiki/2.2-Livro)  
[2.3 Funções](https://github.com/oswaldosantos/capm/wiki/2.3-Fun%C3%A7%C3%B5es)  