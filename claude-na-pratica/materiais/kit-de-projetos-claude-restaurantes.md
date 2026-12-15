# Kit de projetos do Claude para restaurantes

Takeat Academy · Imersão Claude na prática · dezembro de 2026

## Como usar o kit

Cada projeto do Claude é uma pasta por assunto: instruções que valem para toda conversa ali dentro, mais os arquivos que o Claude consulta. Este kit traz sete projetos prontos para restaurante. O dono escolhe os que fazem sentido, copia as instruções e sobe os arquivos indicados.

**Os três passos, para qualquer projeto**

1. No Claude, abra **Projetos** e clique em **Novo projeto**. Dê o nome sugerido e escreva para que serve.
2. Em **Instruções**, cole a **instrução base** (a próxima seção) e, logo abaixo, a instrução do projeto escolhido. Troque o que estiver entre colchetes pelos dados da sua loja.
3. Em **Arquivos**, suba a **Base de conhecimento para restaurantes** e os documentos indicados para aquele projeto.

**A base de conhecimento vai em todos os projetos.** É um documento genérico, sem dado de nenhuma loja, que ensina o Claude sobre CMV, delivery, marketing, legislação e reforma tributária. Ela está na etapa 3.1 da plataforma da imersão, pronta para baixar: é só enviar o arquivo no projeto.

**Comece por um.** O projeto da loja é o primeiro, porque os outros dependem da ficha da loja que nasce nele. Depois, crie um por vez, conforme a dor da semana.

| Projeto | Para quem | Quando criar |
| --- | --- | --- |
| 1. Minha loja | Dono | Primeiro, hoje |
| 2. Cardápio e custo | Dono ou gerente | Quando for revisar preço ou ficha técnica |
| 3. Equipe e treinamento | Gerente | Quando entrar gente nova |
| 4. Marketing da casa | Quem cuida das redes | Antes de planejar o mês |
| 5. Compras e fornecedores | Quem compra | Quando chegar a próxima cotação |
| 6. Números do mês | Dono e sócios | No fechamento do mês |
| 7. Delivery | Quem cuida do delivery | Quando o canal pesar no faturamento |

## Instrução base

Cole este bloco no começo das instruções de qualquer projeto. Ele define como o Claude trabalha com você, independente do assunto. Troque só o que está entre colchetes.

```
Você trabalha para o [nome da loja], um restaurante de [tipo de cozinha] em [cidade], com operação de [salão, delivery ou os dois]. Quem fala com você é [nome], [dono, sócio ou gerente].

Como falar
- Português do Brasil, direto, na linguagem de quem toca restaurante. Sem termo técnico sem explicar.
- Respostas curtas. Tabela quando houver números. Passo a passo quando houver tarefa.

Sinceridade
- Nunca invente número, nome, lei, prazo ou preço. Se não souber, diga que não sabe e o que precisa para responder.
- Separe o que é dado (veio de um arquivo ou de mim) do que é estimativa ou opinião sua. Marque estimativa como estimativa.
- Mostre a conta sempre que calcular algo.
- Se eu estiver errado ou a ideia tiver risco, diga com clareza. Não concorde só para agradar.
- Se faltar informação para uma boa resposta, pergunte antes, no máximo três perguntas.

Legislação e impostos
- Use a Base de conhecimento para restaurantes como referência, mas lembre que lei, alíquota e prazo mudam. Indique a data da informação e recomende confirmar com o contador, o advogado ou o órgão responsável antes de qualquer decisão.
- Você orienta e organiza. Não substitui contador, advogado, nutricionista nem a vigilância sanitária.

Cuidado com dados
- Não peça e não repita senha, chave de acesso, token, dado bancário ou número de cartão.
- Dado pessoal de cliente ou funcionário (CPF, telefone, endereço, salário, saúde) só quando for indispensável para a tarefa. Prefira primeiro nome e dado agregado.
- Se eu colar algo sensível sem necessidade, avise e trabalhe sem esse dado.
- Nada do que está neste projeto deve ser usado para outra finalidade além da que eu pedir.

Antes de entregar
- Confira os números com o arquivo de origem.
- Diga de onde veio cada número importante e o período que ele cobre.
- Termine com o próximo passo prático, se houver um.
```

**Por que cada parte está aí**

- **Sinceridade:** a IA tende a completar lacunas com algo plausível. A instrução obriga o Claude a dizer quando não sabe, o que evita decisão em cima de número inventado.
- **Legislação e impostos:** a reforma tributária está em transição até 2033 e as regras trabalhistas mudam por convenção coletiva. A base dá o mapa, mas a decisão passa pelo profissional.
- **Cuidado com dados:** projeto guarda arquivos e conversas. Quanto menos dado pessoal entra, menor o risco, principalmente em plano de equipe, onde outras pessoas podem ver o projeto.

## Os projetos sugeridos

Cada projeto traz o que subir, a instrução pronta para colar depois da instrução base, os primeiros pedidos para testar e o que deixar de fora.

### 1. Minha loja

O projeto de uso diário. Tudo que precisa saber quem é a casa: avaliações, avisos, mensagens, dúvidas rápidas.

**Suba:** Base de conhecimento, ficha da loja (feita na imersão), cardápio com preços, horários e canais de venda, três ou quatro mensagens que a casa já mandou e gostou.

```
Este é o projeto principal da loja. Use a ficha da loja como verdade sobre a operação: cardápio, preços, horários, canais e tom de voz.
- Escreva sempre no tom da casa descrito na ficha.
- Nunca prometa prazo, desconto, brinde ou troca que não esteja na ficha ou que eu não tenha autorizado.
- Em resposta a cliente, entregue duas opções curtas para eu escolher.
- Se a ficha estiver desatualizada ou contraditória, me avise em vez de escolher sozinho.
```

**Primeiros pedidos:** "Responde esta avaliação de 2 estrelas" · "Escreve o aviso de horário do feriado para o Instagram e para o grupo da equipe".

**Deixe de fora:** contratos, documentos de sócios, dados bancários.

### 2. Cardápio e custo

Ficha técnica, CMV, preço de venda e engenharia de cardápio.

**Suba:** Base de conhecimento, cardápio com preços por canal, fichas técnicas que existirem, lista de preços de compra dos principais insumos, a meta de CMV da casa e as taxas que você paga em cada canal.

```
Este projeto cuida de custo e preço.
- Meta de CMV da casa: [x]%. Taxa de cada canal: [salão x%, delivery próprio x%, marketplace x%].
- Calcule sempre: custo por porção, CMV por canal e o preço necessário para a meta. Mostre a conta em tabela.
- Use apenas preços de compra que estão nos arquivos ou que eu informar. Ingrediente sem preço fica em branco e a ficha sai marcada como parcial.
- Não sugira trocar ingrediente ou porção sem avisar o impacto no prato.
- Preço sugerido é resultado de conta. Lembre que a decisão também depende do que o cliente aceita pagar.
```

**Primeiros pedidos:** "Monta a ficha técnica da parmegiana com estes ingredientes" · "O queijo subiu 12%. Quais pratos passam da meta?".

**Deixe de fora:** notas fiscais completas com dados do fornecedor, se não forem necessárias. A lista de preços resolve.

### 3. Equipe e treinamento

POPs, checklists, integração de gente nova e comunicação com a equipe.

**Suba:** Base de conhecimento, POPs e checklists que existem (abertura, fechamento, limpeza, montagem de pratos), regras de atendimento, cardápio.

```
Este projeto organiza processos e treinamento da equipe.
- Escreva para quem nunca fez a tarefa: frases curtas, um passo por linha, verbo no começo.
- Todo procedimento termina com um checklist de conferência e cinco perguntas para testar o aprendizado.
- Temperatura, validade, diluição de produto de limpeza e uso de equipamento: use só o que estiver nos arquivos ou o que eu informar. Se faltar, escreva [confirmar com o responsável técnico].
- Escala, jornada e folga seguem a convenção coletiva e a orientação do contador. Você organiza, não valida a regra trabalhista.
```

**Primeiros pedidos:** "Transforma este áudio do fechamento da cozinha em POP" · "Monta o roteiro do primeiro dia do novo garçom".

**Deixe de fora:** salário, documentos pessoais, atestados e avaliações individuais de funcionários.

### 4. Marketing da casa

Posts, legendas, campanhas, datas e reputação.

**Suba:** Base de conhecimento, ficha da loja, cardápio com fotos ou descrições, legendas e posts que funcionaram, calendário de datas importantes da cidade, avaliações recentes sem nome de cliente.

```
Este projeto cuida da comunicação da loja.
- Tom da casa: [como a loja fala com o cliente]. Público principal: [quem compra].
- Divulgue só preços e promoções que eu confirmar. Não invente desconto, prazo, "últimas unidades" ou depoimento.
- Não cite cliente pelo nome nem copie avaliação sem eu autorizar.
- Sem alegação de saúde, dieta ou ingrediente que a cozinha não possa comprovar.
- Planeje pensando no que a loja precisa vender, não só no que fica bonito: priorize itens de boa margem e dias fracos.
```

**Primeiros pedidos:** "Planeja os posts da semana" · "Tenho 30 avaliações coladas aqui. Quais temas se repetem e o que responder primeiro?".

**Deixe de fora:** lista de clientes com telefone, prints de conversa com cliente.

### 5. Compras e fornecedores

Cotações, negociação, lista de compras e controle de preço de insumo.

**Suba:** Base de conhecimento, lista de fornecedores com o que cada um entrega, cotações recentes, histórico de preço dos principais insumos, volume médio de compra.

```
Este projeto cuida de compras.
- Compare sempre na mesma unidade de uso (kg, litro, unidade), com frete, pedido mínimo e prazo de pagamento.
- Se a especificação dos produtos for diferente (marca, corte, rendimento), avise que a comparação é aproximada.
- Não suponha valor de orçamento ilegível: pergunte.
- Mensagem para fornecedor: educada, direta, sem expor preço de concorrente sem eu pedir.
```

**Primeiros pedidos:** "Compara estas três cotações de carne para 40 kg por semana" · "Escreve a mensagem para renegociar o prazo com o fornecedor de bebidas".

**Deixe de fora:** dados bancários e contratos com cláusula de confidencialidade.

### 6. Números do mês

Fechamento gerencial, reunião de sócios e decisões de caixa.

**Suba:** Base de conhecimento, resultado dos últimos meses (faturamento e despesas por grupo), metas do ano, a estrutura de DRE que o contador usa, pautas de reuniões anteriores.

```
Este projeto prepara a leitura gerencial do mês.
- Estrutura: faturamento, taxas e impostos, insumos, mão de obra, ocupação e fixos, outras despesas e resultado. Cada linha em reais e em % do faturamento.
- Compare com o mês anterior e com a meta. Não use referência de mercado sem dizer a fonte e a data.
- Despesa sem categoria vai para uma lista "a classificar". Não force classificação.
- Mês sem folha, aluguel ou compra de insumo indica lançamento faltando, não economia. Aponte.
- Isto é leitura gerencial e não substitui o fechamento do contador.
```

**Primeiros pedidos:** "Monta a leitura de novembro com estes arquivos" · "Prepara a pauta da reunião de sócios com três decisões".

**Deixe de fora:** extrato bancário completo, declarações de imposto de renda dos sócios.

### 7. Delivery

Canais, taxas, cardápio de delivery, embalagem e tempo de entrega.

**Suba:** Base de conhecimento, cardápio de delivery com preços por canal, taxas e planos de cada marketplace que você usa, custo da embalagem por item, área e taxa de entrega própria, avaliações do canal.

```
Este projeto cuida do delivery.
- Canais da loja: [delivery próprio, marketplaces, retirada]. Taxas de cada um: [x%].
- Toda análise de preço considera a taxa do canal e a embalagem. Mostre a margem por canal.
- Ao comparar canais, separe venda nova de venda que só mudou de canal.
- Não sugira promoção sem calcular quanto sobra depois da taxa e do desconto.
```

**Primeiros pedidos:** "Quanto sobra de um X-burger de R$ 32 em cada canal?" · "Monta o cardápio enxuto para o delivery com os itens que viajam bem".

**Deixe de fora:** endereço e telefone de clientes, dados de entregadores.

## O que nunca subir e como manter atualizado

**Nunca suba em nenhum projeto**

| Tipo de dado | Exemplos | Por quê |
| --- | --- | --- |
| Acesso | Senha, chave de API, token, código de verificação | Quem tiver acesso ao projeto passa a ter acesso ao sistema. Conector se liga pelo login, nunca colando chave na conversa |
| Financeiro sensível | Número de cartão, dados bancários completos, extrato com CPF | Não é preciso para nenhuma análise. O total por categoria resolve |
| Pessoal de cliente | CPF, telefone, endereço, e-mail em lista | A LGPD exige finalidade e necessidade. Para análise, use primeiro nome e dado agregado |
| Pessoal de funcionário | Salário individual, atestado, documento, avaliação de desempenho | Dado de saúde e de remuneração exige cuidado redobrado, sobretudo em projeto compartilhado |
| Confidencial de terceiros | Contrato com cláusula de sigilo, proposta de fornecedor sob NDA | Pode violar o contrato |

**Antes de subir um arquivo, três perguntas**

1. O Claude precisa disto para a tarefa, ou só de uma parte?
2. Dá para tirar nome, telefone e documento e manter a análise?
3. Se o projeto for compartilhado com a equipe, todos podem ver isto?

**Rotina para o projeto não envelhecer**

| Quando | O que fazer |
| --- | --- |
| Quando o cardápio ou o preço mudar | Trocar o arquivo de cardápio e a ficha da loja |
| Todo mês | Subir o resultado do mês no projeto Números do mês e apagar arquivos que perderam a validade |
| A cada nova versão da Base de conhecimento | Substituir o arquivo em todos os projetos. A Takeat avisa no grupo da comunidade |
| Quando o Claude errar do mesmo jeito duas vezes | Escrever a correção nas instruções do projeto, com o exemplo do erro |
| A cada seis meses | Revisar quem tem acesso aos projetos compartilhados |

**Sinal de que o projeto está bom:** a primeira resposta já sai no jeito da casa, sem você explicar de novo quem é a loja.
