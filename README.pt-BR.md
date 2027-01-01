# EF86 (6267) — modelo SPICE para baixa tensão de placa (Va) e corrente de G2

[English](README.md) · **Português (Brasil)**

[Modelo SPICE](ef86_diego.lib) · [Teste no ngspice](#experimente-no-ngspice)

## Para onde vai a corrente?

Baixei a tensão de placa de uma EF86 de 50 V para 10 V no simulador. Nos dois casos, o simulador indicou cerca de 307 µA no cátodo. Se eu olhasse só para o cátodo, teria perdido a parte mais interessante.

**A corrente na segunda grade mais que dobrou.**

| Tensão de placa | Corrente de placa | Corrente de G2 |
|---|---:|---:|
| 50 V | 242 µA | 65 µA |
| 10 V | 172 µA | 135 µA |

São previsões do modelo em baixa tensão, ainda sem confirmação em bancada. Mantive G1 em −0,86 V e G2 em +28 V, sempre em relação ao cátodo.

## Por que fui atrás disso

Eu queria usar a segunda grade da EF86, a G2, para devolver parte do sinal de saída de um amplificador à entrada. Havia um detalhe. No meu circuito, G2 recebe alimentação por um resistor. Quando a grade recolhe mais elétrons, a queda de tensão nesse resistor aumenta. E a própria tensão que controla a válvula muda junto.

Foi aí que a pergunta ficou interessante. **Se eu sei quanta corrente passa pelo cátodo, como descubro quanto vai para a placa e quanto fica em G2?**

## O que encontrei nas curvas antigas

Fui buscar uma explicação no manual de válvulas da RCA de 1959. Para pesquisar o texto nas páginas escaneadas, usei reconhecimento de caracteres. Para os gráficos, precisei recuperar as coordenadas de cada traço.

Na ficha da [Philips](https://frank.pocnet.net/sheets/030/e/EF86.pdf), cataloguei 37 curvas. Algumas das mais úteis em baixa tensão traziam uma pista incompleta. Com a EF86 ligada como triodo, placa e G2 estão juntas e o gráfico mostra a soma das duas correntes.

A [Tesla](https://tubedata.jp/sheets/183/e/EF86.pdf#page=9) publicou as correntes separadas nas páginas 9 e 11. Dessas duas páginas saíram 431 pontos. Só que a Tesla manteve a placa em 250 V. Eu queria saber o que acontecia com algumas dezenas de volts.

Cruzei os dados no MATLAB, ajustei as equações e exportei o modelo para SPICE. Com placa e G2 em baixa tensão ao mesmo tempo, a divisão de corrente é uma extrapolação. Seria interessante repetir o teste da tabela numa EF86 real e comparar as duas correntes.

## Experimente no ngspice

Salve o trecho abaixo como `teste.cir` na mesma pasta de [ef86_diego.lib](ef86_diego.lib) e rode `ngspice -b teste.cir`. Depois troque `50` por `10` na linha que começa com `VA` e rode de novo.

```spice
EF86 - ponto de teste
.include ef86_diego.lib
VA a 0 50
VS tela 0 28
VG grade 0 -0.86
X1 a tela grade 0 EF86_DIEGO
.op
.print op i(VA) i(VS) i(VG)
.end
```

Compare as duas primeiras colunas de corrente. O ngspice mostra sinal negativo quando a fonte fornece corrente.

<details>
<summary>Pinagem, referências e limites do modelo</summary>

O subcircuito <code>EF86_DIEGO</code> recebe os nós na ordem <strong>A, G2, G1, K</strong>. G3 está ligada internamente ao cátodo. O modelo pressupõe a válvula aquecida. A corrente de G1 positiva segue a aproximação de [Ayumi Nakabayashi para a 6267](https://ayumi.cava.jp/audio/index.html).

Nos pontos reservados para conferência, o erro RMS foi de 0,105 mA para a corrente de placa na curva B da Philips e de 0,082 mA para a corrente de G2 na página 11 da Tesla. Esses números descrevem os conjuntos de curvas. A precisão do exemplo de baixa tensão ainda precisa ser verificada em bancada.

</details>
