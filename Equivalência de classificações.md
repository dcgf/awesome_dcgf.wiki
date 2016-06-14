# Equivalência de classificações

Para os anos 2013, 2014 e 2015, é possível fazer a equivalência entre a 
Ação 7009 e o Elemento 97.

```r
merge(
despesa[ELEMENTO_COD == 97, 
        .(ELEM_97 = sum(VALOR_EMPENHADO)), 
        by = c("ANO", "MODALIDADE_COD")]
,
despesa[ACAO_COD == 7009,
        .(ACAO_7009 = sum(VALOR_EMPENHADO)), 
        by = c("ANO", "MODALIDADE_COD")]
,
by = c("ANO", "MODALIDADE_COD"))
```

Para o ano de 2015 é possível fazer a equivalência entre Ações e Modalidade 91 
com Elemento Item 4104.

```r
merge(
despesa[UO_COD == 4291 & 
        MODALIDADE_COD == 91 &
        ACAO_COD %in% c(4030, 4225, 4263, 4264, 4265, 4344, 4371, 4375),
        .(ACAO = sum(VALOR_EMPENHADO)),
        by = c("ANO", "MODALIDADE_COD")]
,
despesa[UO_COD == 4291 & 
        ELEMENTO_ITEM_COD == 4104,    
        .(ITEM = sum(VALOR_EMPENHADO)),
        by = c("ANO", "MODALIDADE_COD")]
, 
by = c("ANO", "MODALIDADE_COD"))
```