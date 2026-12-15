# Base de conhecimento para restaurantes

Takeat Academy · Imersão Claude na prática · dezembro de 2026

## Como usar este documento

Este documento dá ao Claude o contexto de mercado que todo restaurante brasileiro compartilha. Ele não tem dado de nenhuma loja. Os dados da loja ficam nos outros arquivos do projeto.

**Instruções para o Claude**

- Use este documento como referência de conceitos, contas e regras gerais. Os arquivos da loja e o que o dono informar valem mais do que qualquer média daqui.
- As informações são de dezembro de 2026. Lei, alíquota, prazo e taxa de plataforma mudam. Ao usar qualquer um desses pontos, diga a data da informação e recomende confirmar com o contador, o advogado, o órgão responsável ou a plataforma.
- Faixas de referência de mercado são ponto de partida, não meta. Compare a loja primeiro com ela mesma, depois com a meta que o dono definir, e só então com a faixa de mercado, citando a fonte.
- Quando a dúvida for jurídica, tributária, trabalhista ou sanitária e envolver decisão, organize as perguntas para o profissional em vez de decidir.
- Convenções coletivas, leis estaduais e regras municipais variam por cidade. Este documento traz só a regra federal. Pergunte a cidade e o estado quando isso mudar a resposta.

**Contexto do setor**

A alimentação fora do lar é grande, competitiva e de margem apertada. Segundo a Abrasel, o setor faturou R$ 495 bilhões em 2025, contra R$ 455 bilhões em 2024. Mesmo assim, a rentabilidade oscila mês a mês: na pesquisa nacional da Abrasel de outubro de 2026, 40% das empresas tiveram lucro, 38% ficaram em equilíbrio e 22% operaram com prejuízo. Movimento alto não garante lucro, por isso o controle de custo pesa tanto.

## Indicadores e contas da operação

### CMV: custo da mercadoria vendida

É quanto custaram os insumos do que foi vendido no período. Comida, bebida e embalagem entram. Mão de obra fica em linha separada.

```latex
\text{CMV} = \text{Estoque inicial} + \text{Compras} - \text{Estoque final}
```

```latex
\text{CMV \%} = \frac{\text{CMV}}{\text{Faturamento}} \times 100
```

**Faixas de referência.** A cartilha da Abrasel indica CMV entre 25% e 40% do faturamento, conforme o tipo de operação: fast food e autosserviço tendem à parte de baixo, à la carte e cardápio elaborado à parte de cima. Um guia de investimento do Sebrae SP cita faixa de 32% a 45%. Use as faixas como alerta, nunca como meta pronta.

**Leitura.** CMV real acima do teórico (o da ficha técnica) aponta porção maior que a ficha, desperdício, erro de pedido, furto ou compra mais cara. CMV abaixo da faixa pode indicar porção reduzida ou insumo pior que o prometido, o que afeta a recompra.

**Cuidado.** O CMV do mês só é confiável com contagem de estoque no início e no fim. Sem contagem, o número mostra compras, não consumo.

### Ficha técnica e preço

A ficha técnica lista ingredientes, quantidade por porção, fator de perda na limpeza e no preparo, e o custo por porção.

```latex
\text{Custo do ingrediente} = \frac{\text{Quantidade usada} \times \text{Preço por unidade}}{\text{Rendimento}}
```

```latex
\text{Preço para a meta} = \frac{\text{Custo por porção}}{\text{Meta de CMV}}
```

Exemplo: um prato com R$ 12 de insumos vendido a R$ 40 tem CMV de 30%. Com meta de 30%, o preço já está no ponto. Com meta de 28%, o preço necessário é R$ 12 ÷ 0,28 = R$ 42,86.

Canal com taxa (marketplace, cartão) reduz o que sobra do preço. Para manter a mesma meta sobre a receita líquida:

```latex
\text{Preço no canal} = \frac{\text{Custo por porção}}{\text{Meta de CMV} \times (1 - \text{taxa do canal})}
```

### Custo de pessoal

Salários, encargos, benefícios e extras da equipe. O mesmo guia do Sebrae SP cita faixa de 18% a 30% do faturamento. A soma de CMV e custo de pessoal é o principal bloco de custo da operação e vale acompanhar junto, todo mês.

### Outros indicadores úteis

| Indicador | Conta | Para que serve |
| --- | --- | --- |
| Ticket médio | Faturamento ÷ número de pedidos ou contas | Ver se a casa vende mais por cliente ou só mais clientes |
| Ticket por pessoa | Faturamento do salão ÷ pessoas atendidas | Comparar dias e turnos no salão |
| Giro de mesa | Ocupações no turno ÷ número de mesas | Medir aproveitamento do salão no pico |
| Participação por canal | Faturamento do canal ÷ faturamento total | Ver a dependência de cada canal |
| Margem de contribuição do item | Preço praticado − custo da ficha − taxa do canal | Decidir o que destacar, reprecificar ou tirar |
| Ponto de equilíbrio | Custos fixos ÷ margem de contribuição média em % | Saber quanto precisa vender para não ter prejuízo |

### Engenharia de cardápio

Cada item cai em um de quatro grupos, comparando volume de venda e margem dentro da mesma categoria:

| Grupo | Vende | Margem | Ação comum |
| --- | --- | --- | --- |
| Carro-chefe | Muito | Alta | Proteger e destacar |
| Vende muito, sobra pouco | Muito | Baixa | Rever ficha, porção, fornecedor ou preço |
| Joia escondida | Pouco | Alta | Dar visibilidade: posição, foto, sugestão da equipe |
| Só ocupa espaço | Pouco | Baixa | Avaliar retirada |

Antes de tirar um item, veja se ele aparece em muitos pedidos. Item de margem baixa que puxa o pedido pode estar trazendo o cliente.

### DRE gerencial simples

```
Faturamento
(-) Taxas de canal, cartão e impostos sobre a venda
= Receita líquida
(-) Insumos e mercadoria (CMV)
= Margem bruta
(-) Custo de pessoal
(-) Ocupação e fixos (aluguel, energia, água, gás, sistemas)
(-) Outras despesas (marketing, manutenção, financeiras)
= Resultado do mês
```

Cada linha em reais e em percentual do faturamento. Gorjeta e taxa de serviço não são receita da casa (ver Legislação).

## Delivery

### Os canais

| Canal | Quem entrega | Custo principal | O que a loja controla |
| --- | --- | --- | --- |
| Marketplace com entrega da plataforma | Entregadores da plataforma | Comissão maior sobre o pedido, taxa de pagamento online, mensalidade | Cardápio, preço, tempo de preparo |
| Marketplace com entrega própria | A loja | Comissão menor, taxa de pagamento online, custo do entregador | Também a logística |
| Delivery próprio (site, app, WhatsApp) | A loja ou empresa contratada | Taxa de cartão ou Pix, entregador, marketing para atrair pedido | Tudo, inclusive o dado do cliente |
| Retirada no balcão | O cliente | Taxa de cartão ou Pix | Tudo |

### Taxas de referência

Nos planos públicos do principal marketplace de delivery do país, consultados em 2026, a comissão é de 12% no plano em que a loja entrega e 23% no plano em que a plataforma entrega, mais taxa de pagamento online entre 3,2% e 3,5% conforme a fonte, e mensalidade para quem vende acima de R$ 1.800 no mês. Na conta de uma fonte, uma venda de R$ 100 no plano com entrega própria deixa R$ 84,80 antes de insumos, embalagem e entrega.

Taxas e planos mudam e podem ser negociados. Use sempre o contrato e o extrato de repasse da loja.

### O que muda na margem

- **Preço por canal.** O mesmo prato pode precisar de preço diferente em cada canal para manter a margem. Use a fórmula de preço no canal da seção anterior.
- **Embalagem.** Entra no custo do item de delivery. Some na ficha técnica do canal.
- **Promoção e cupom.** Desconto incide antes ou depois da comissão, conforme a regra da plataforma. Calcule o que sobra antes de aderir.
- **Cardápio de delivery.** Mais enxuto que o do salão, com itens que viajam bem e preparo rápido no pico.
- **Tempo.** Atraso e pedido frio derrubam avaliação e posição no aplicativo. Acompanhe tempo de preparo por item e por horário.
- **Dado do cliente.** No delivery próprio a loja pode construir relacionamento e recompra. No marketplace, o acesso ao cliente é limitado pelas regras da plataforma.

### Perguntas que a análise de delivery deve responder

1. Quanto sobra, em reais, de cada item em cada canal, depois de taxa, embalagem e entrega?
2. Qual a participação de cada canal no faturamento e como ela mudou?
3. O crescimento de um canal é venda nova ou venda que saiu do salão ou de outro canal?
4. Quais itens atrasam o pedido no pico?

## Marketing e relacionamento

Marketing de restaurante bom vende o que a loja precisa vender, no dia em que a loja precisa vender. Post bonito de item que não dá margem não ajuda o caixa.

### Onde o cliente decide

| Canal | Papel | Cuidados |
| --- | --- | --- |
| Perfil da empresa no Google | Achar a loja, ver horário, fotos, cardápio e avaliações | Horário sempre certo, inclusive em feriado. Fotos reais e recentes. Responder avaliações |
| Instagram e outras redes | Desejo, novidade, bastidor, prova social | Constância vale mais que volume. Preço e promoção sempre confirmados |
| WhatsApp | Pedido, reserva, aviso e retorno de cliente | Só para quem já é cliente ou pediu contato. Oferecer saída para quem não quer receber |
| Avaliações nos aplicativos | Posição no aplicativo e confiança | Responder rápido, sem discutir, oferecendo caminho para resolver |

### Práticas que funcionam

- **Calendário por necessidade.** Planeje a semana olhando dias fracos e itens de boa margem que vendem pouco.
- **Datas fortes.** Para o setor, Dia das Mães é a segunda data de maior movimento do ano, segundo a Abrasel. Planeje cardápio, equipe e comunicação com antecedência.
- **Responder avaliação.** Agradecer o elogio citando um detalhe. Na reclamação: reconhecer, não culpar o cliente, dizer o que muda e oferecer contato direto. Nunca expor dado do pedido em resposta pública.
- **Recorrência.** Cliente que já comprou volta com mais facilidade que um cliente novo. Programa de fidelidade, mensagem de retorno para quem sumiu e novidade para quem compra sempre.
- **Prova social real.** Foto de cliente e depoimento só com autorização. Nunca invente avaliação.

### Limites da comunicação

- Preço divulgado tem que ser o preço cobrado. Oferta vincula a loja pelo Código de Defesa do Consumidor.
- Sem alegação de saúde, de dieta ou de ingrediente que a cozinha não possa comprovar.
- Contato com cliente por mensagem segue a LGPD: finalidade clara, dado mínimo e respeito a quem pede para sair.

## Legislação

Regra federal, resumida. Estado, município e convenção coletiva podem acrescentar exigências. Decisão passa pelo profissional responsável.

### Sanitária: boas práticas

- A **RDC 216/2004 da Anvisa** é o regulamento técnico de boas práticas para serviços de alimentação. Ela cobre instalações, higiene, controle de pragas, água, manipuladores, recebimento, armazenamento, preparo, exposição e transporte do alimento.
- O estabelecimento precisa de **Manual de Boas Práticas** e de **POPs** (procedimentos operacionais padronizados), além de um responsável pela manipulação capacitado e de capacitação periódica da equipe.
- Estados e municípios complementam a RDC 216 com normas próprias e listas de verificação, como a Portaria CVS 5/2013 em São Paulo e a Portaria SES 799/2023 no Rio Grande do Sul.
- Temperaturas, prazos de validade e diluição de produtos de limpeza seguem a norma e o manual da loja. O Claude não deve completar esses valores de memória: peça o manual ou indique confirmar com o responsável técnico.

### Consumidor

Código de Defesa do Consumidor, Lei 8.078/1990, e orientações de Procons e do Idec:

| Situação | Regra |
| --- | --- |
| Consumação mínima | Proibida. Considerada prática abusiva (art. 39), mesmo com outro nome |
| Couvert de mesa (pães, petiscos) | Só pode ser cobrado se o cliente for consultado antes de servir |
| Couvert artístico | Só com apresentação ao vivo, com valor informado de forma clara e prévia. Telão ou transmissão de jogo não contam |
| Taxa de serviço (10%) | Sempre opcional. A casa deve informar que é facultativa, o percentual e o valor |
| Multa por perda de comanda | Abusiva. O controle do consumo é responsabilidade do estabelecimento |
| Preço e oferta | Preço visível e informação clara. O que foi anunciado vincula a loja |

### Trabalho

**Gorjeta e taxa de serviço (Lei 13.419/2017, que alterou o art. 457 da CLT)**

- Gorjeta, espontânea ou cobrada como taxa de serviço, não é receita do empregador. Pertence aos trabalhadores.
- Critérios de rateio são definidos em convenção ou acordo coletivo. Sem previsão, em assembleia dos trabalhadores.
- A empresa pode reter parte para custear encargos: até 20% no Simples Nacional e até 33% nos demais regimes.
- O salário fixo e o percentual de gorjeta são anotados na carteira e no contracheque. Se a casa suspender a cobrança que existe há mais de um ano, a média dos últimos 12 meses é incorporada ao salário.

**Fim da escala 6x1**

- O Congresso promulgou em 16 de outubro de 2026 a emenda constitucional que reduz a jornada máxima de 44 para 40 horas semanais, com dois dias de descanso e sem redução de salário.
- A transição tem duas etapas: 42 horas semanais cerca de 60 dias após a publicação, com previsão para dezembro de 2026, e 40 horas um ano depois. Confirme as datas exatas de vigência com o contador.
- O impacto em escala e custo de pessoal é direto. Em pesquisa de novembro de 2026, 87% dos empresários ouvidos pela Abrasel disseram que vai ser preciso reajustar preços.
- Escala, banco de horas e regimes especiais seguem a convenção coletiva da categoria na cidade.

### Dados pessoais (LGPD)

A Lei Geral de Proteção de Dados (Lei 13.709/2018) vale para dado de cliente e de funcionário.

- Colete só o necessário para uma finalidade clara: entrega, programa de fidelidade, contato autorizado.
- Guarde com segurança e por tempo justificado. Limite quem acessa.
- Atenda pedidos de acesso, correção e exclusão.
- Mensagem de marketing só para quem consentiu ou já é cliente, sempre com opção de sair.
- Dado de saúde de funcionário (atestado) é dado sensível e exige cuidado maior.
- Ao usar IA: anonimizar ou agregar antes de enviar, e não subir listas de clientes com contato em projeto compartilhado.

## Tributos e reforma tributária

A reforma do consumo (Emenda Constitucional 132/2023, regulamentada pela Lei Complementar 214/2025 e alterada pela LC 227/2026) troca cinco tributos por dois. A **CBS**, federal, substitui PIS e Cofins. O **IBS**, de estados e municípios, substitui ICMS e ISS. A transição vai de 2026 a 2033.

### Cronograma

| Ano | O que acontece |
| --- | --- |
| 2026 | Ano de teste: notas fiscais destacam CBS de 0,9% e IBS de 0,1%, compensados com PIS e Cofins, com dispensa de recolhimento para quem cumpre as obrigações acessórias. As alíquotas de teste não se aplicam a optantes do Simples Nacional |
| 2027 | CBS passa a ser cobrada e PIS e Cofins são extintos. IBS segue em teste, com 0,1% |
| 2028 | IBS ainda em teste. ICMS e ISS continuam integrais |
| 2029 a 2032 | Substituição gradual de ICMS e ISS pelo IBS, ano a ano |
| 2033 | ICMS e ISS deixam de existir. Modelo novo completo |

### Regime específico de bares e restaurantes

- Os artigos 273 a 276 da LC 214/2025 criam um regime específico para o fornecimento de alimentação por bares, restaurantes e lanchonetes, com redução de 40% nas alíquotas de IBS e CBS.
- O regime vale também para bebidas não alcoólicas preparadas no próprio estabelecimento.
- Bebidas alcoólicas ficam fora do regime específico, inclusive drinques preparados no local.
- Quem compra do restaurante no regime específico não pode aproveitar crédito, o que pesa em vendas para empresas.
- Especialistas citam deduções na base de cálculo, como gorjetas e valores cobrados por intermediadores.
- Na prática, a loja precisa separar nas notas fiscais o que está no regime específico e o que não está. Cadastro de produto e parametrização fiscal do sistema viram assunto de gestão.

### Simples Nacional

- O Simples continua. A partir de 2027, a empresa do Simples escolhe como recolher IBS e CBS: dentro da guia única (DAS) ou pelo regime regular, por fora, mantendo os demais tributos no Simples. Esse modelo é chamado de híbrido.
- Dentro do DAS, a empresa paga alíquota reduzida e transfere crédito menor para quem compra dela. Por fora, paga a alíquota cheia e transfere crédito integral. Para quem vende direto ao consumidor final, como a maioria dos restaurantes, o material do Sebrae aponta o recolhimento dentro do Simples como o mais vantajoso.
- A opção é feita no Portal do Simples Nacional. Quem escolher em março de 2027 passa ao regime regular no segundo semestre de 2027.

### O que o Claude deve fazer com isso

- Explicar o cronograma e os conceitos, e ajudar a organizar o cadastro de produtos separando comida, bebida não alcoólica preparada e bebida alcoólica.
- Não calcular imposto devido nem recomendar regime. Montar as perguntas para o contador: regime atual, impacto do regime específico, peso das bebidas alcoólicas no faturamento, vendas para empresas, opção no Simples.
- Lembrar que regulamentos e prazos ainda estão sendo publicados e que a data desta base é dezembro de 2026.

## Glossário

| Termo | O que é |
| --- | --- |
| CMV | Custo da mercadoria vendida: insumos do que foi vendido no período |
| CMV teórico | O custo que a ficha técnica diz que deveria ter sido gasto |
| Ficha técnica | Receita padronizada com quantidades, perdas e custo por porção |
| Fator de rendimento | Quanto sobra do ingrediente depois de limpar e preparar |
| Margem de contribuição | Preço praticado menos custo do item e taxa do canal |
| Ticket médio | Faturamento dividido pelo número de pedidos ou contas |
| Ponto de equilíbrio | Faturamento mínimo para cobrir custos fixos |
| Marketplace | Aplicativo que reúne várias lojas e cobra comissão por pedido |
| Taxa de serviço | Os 10% opcionais na conta. É gorjeta e pertence à equipe |
| Couvert | De mesa: petiscos servidos antes do prato. Artístico: cobrança por apresentação ao vivo |
| POP | Procedimento operacional padronizado: o passo a passo escrito de uma tarefa |
| Manual de Boas Práticas | Documento exigido pela RDC 216 que descreve como a loja garante a higiene do alimento |
| CBS e IBS | Os tributos que substituem PIS, Cofins, ICMS e ISS na reforma tributária |
| Regime específico | Tratamento próprio de bares e restaurantes na reforma, com alíquota reduzida |
| Simples híbrido | Empresa do Simples que recolhe IBS e CBS por fora da guia única |
| LGPD | Lei Geral de Proteção de Dados, Lei 13.709/2018 |

## Fontes consultadas

Consultadas em dezembro de 2026.

- [Abrasel: CMV de referência e faturamento do setor em 2025 (Central do Varejo)](https://centraldovarejo.com.br/?p=45839)
- [Abrasel: lucro, equilíbrio e prejuízo em outubro e reajuste com o fim da 6x1 (Mercado & Eventos)](https://www.mercadoeeventos.com.br/?p=736323)
- [Abrasel: Dia das Mães como segunda maior data do setor (InfoMoney)](https://www.infomoney.com.br/?p=3314568)
- [Sebrae SP: guia de investimento para restaurante, faixas de CMV e custo de mão de obra](https://bibliotecas.sebrae.com.br/chronus/ARQUIVOS_CHRONUS/bds/bds.nsf/f1d67175ca95c4ee65cbb669c2e99723/$File/SP_guiadeinvestimentorestaurante_17.pdf.pdf)
- [Planos públicos de marketplace de delivery (Plusdin)](https://plusdin.com.br/vender-no-ifood/)
- [Exemplo de repasse por venda de R$ 100 (Diário do Pará)](https://diariodopara.com.br/seu-bolso/veja-como-cadastrar-uma-loja-escolher-plano-e-calcular-taxas-no-ifood/)
- [RDC 216/2004 da Anvisa (Legisweb)](https://www.legisweb.com.br/legislacao/?id=100899)
- [Cartilha da Anvisa sobre boas práticas (CVS SP)](https://cvs.saude.sp.gov.br/zip/cartilha_anvisa_gicra_final.pdf)
- [Portaria SES 799/2023 do Rio Grande do Sul](https://estado.rs.gov.br/upload/arquivos/portaria-ses-799-2023.pdf)
- [Idec: consumação mínima, couvert e taxa de serviço](https://idec.org.br/node/21884)
- [Procon MPMG: couvert artístico, telão e taxa de serviço](https://www.mpmg.mp.br/portal/menu/comunicacao/noticias/vai-torcer-para-o-brasil-vencer-a-noruega-confira-as-dicas-do-procon-mpmg-para-consumidores-em-bares-e-restaurantes.shtml)
- [Lei 13.419/2017, gorjetas (Planalto)](https://planalto.gov.br/ccivil_03/_Ato2015-2018/2017/Lei/L13419.htm)
- [Retenção de 20% e 33% da gorjeta (TNH1)](https://www.tnh1.com.br/noticia/nid/lei-da-gorjeta-determina-que-valores-sejam-destinados-aos-trabalhadores/)
- [Promulgação do fim da escala 6x1 (O Liberal)](https://www.oliberal.com/economia/congresso-nacional-promulga-fim-da-escala-de-trabalho-6x1-1.1183203)
- [Etapas de 42 e 40 horas (Mercado & Eventos)](https://www.mercadoeeventos.com.br/?p=729609)
- [Cronograma da reforma tributária (Solides)](https://solides.com.br/blog/cronograma-da-reforma-tributaria/)
- [Ano de teste e Simples Nacional (Contábeis)](https://www.contabeis.com.br/noticias/80809/regras)
- [Regime específico: redução de 40% e bebidas alcoólicas (NetCPA)](https://netcpa.com.br/colunas/reforma-tributaria-o-cardapio-encolheu-para-bares-e-restaurantes/28110)
- [Regime específico para bebidas não alcoólicas preparadas (Econet)](https://blog.econeteditora.com.br/?p=26865)
- [Deduções da base no regime específico (O Povo)](https://www.opovo.com.br/noticias/economia/2026/03/16/amp/reforma-tributaria-nao-e-so-questao-financeira-mas-tecnologica-diz-especialista.html)
- [Simples Nacional e opção pelo regime regular (Agência Gov)](https://agenciagov.ebc.com.br/noticias/202609/empresas-do-simples-nacional-ja-podem-optar-pelo-recolhimento-de-ibs-e-cbs-fora-do-regime-unificado)
- [Sebrae: reforma tributária para pequenos negócios](https://sebrae.com.br/Sebrae/Portal%20Sebrae/Reforma%20tributaria/CTDs/Reforma_Tribut%C3%A1ria_Pequenos_Neg%C3%B3cios_-_ebook.pdf)
