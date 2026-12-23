# Dados ambientais

Reserva legal e áreas de preservação permanente (APP) dos imóveis rurais, como aparecem na [Consulta Pública do CAR](https://consulta.car.gov.br).

O acervo cresce todas as noites. Primeiro entram os imóveis com embargo do Ibama, depois os que tiveram vegetação derrubada depois de julho de 2019.
Um imóvel que ainda não está aqui é lido na hora, quando alguém o abre no [NossoCAR](https://nossocar.github.io/nossocar/).

| O quê | Onde |
|---|---|
| Quantos imóveis por estado | [`situacao.json`](https://nossocar.github.io/dados-ambientais/situacao.json) |
| O acervo inteiro, um arquivo por estado | [Release `acervo`](https://github.com/nossocar/dados-ambientais/releases/tag/acervo) |
| O que aconteceu em cada noite | [`noites/`](noites) |

Cada linha do acervo é uma lista: código do imóvel, dia da recarga do Sicar, dia da versão e os desenhos, cada um com o nome da camada, a área em m² e o contorno.
O contorno usa o mesmo formato do NossoCAR (`geo.decodificar`, com 5 casas decimais, cerca de 1 metro).

São áreas declaradas pelo dono e calculadas pelo Sicar. Não são prova de que a vegetação existe nem de que falta.

O código que faz a leitura está em [nossocar/nossocar](https://github.com/nossocar/nossocar), em `nossocar/verde.py` e `verde/`.
