capm
====

`capm` é um pacote para o [R](http://www.r-project.org/), um software de código aberto para computação estatística y gráfica.


`capm` faz referência às siglas em inglés de **M**anejo **P**oblacional de **A**nimaiss de **C**ompanhia (**C**ompanion **A**nimal **P**opulation **M**anagement). É uma iniciativa para guiar y automatizar análises quantitativas que dão suporte ao manejo populacional de animais de companhia.

A versão actual oferece funções que permitem implementar o seguinte fluxo de trabalho:

1. Selecção de unidades amostrais para desenhos amostrais (piloto/final) simples y complexos.
2. Mapeamento de unidades primárias de amostragem a serem visitadas (deseños complexos).
3. Cálculo do tamanho e composição para deseños amostrais complexos.
4. Repetição dos passos 1 e 2 para a amostra final, se começou-se com uma amostra piloto.
5. Estimação de características demográficas (totais, proporções, médias y razões).
6. Construção de pirâmides populacionais, condicionadas pelo sexo, a idade e outra variável categórica como o estado reprodutivo.
7. Avaliação dos efeitos produzidos por intervenções de manejo populacional, por meio de modelagem matemática.
8. Priorização das intervenções de acordo com o efeito que produzem, por meio de análises de sensibilidade.

Você pode usar a função `install_github()` do pacote `devtools` para instalar versão em desenvolvimento o esperar por uma versão mais estável no repositório oficial do [CRAN](http://cran.r-project.org/).

Si usted encuentra algún error o tiene sugerencias para mejorar o incluir funcionalidad en el `capm`, será un placer saberlo. Por favor entre en contacto para conocer mejor sus necesidades.

If you find any error or have suggestions to improve or include functionality to `capm` I will glad to know it. Please get in touch so I can better understand your needs.

**Versão em desenvolvimento atual:** 0.2.3