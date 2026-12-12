# Fish Audio é seguro? O que os termos dizem sobre treino de IA, clonagem de voz e uso comercial (com tabela de planos do Free ao Enterprise)

Fish Audio é seguro para o uso mais comum: texto que você mesmo escreveu, voz sua ou com autorização por escrito, conteúdo que seria publicado de qualquer forma. O risco muda de tamanho conforme três coisas bem concretas: o texto que você cola na caixa de geração, a voz que você escolhe clonar e o plano em que você está.

Nos planos padrão, quem leu os termos de uso linha por linha relata que conteúdo enviado e dados de uso podem ser aplicados no desenvolvimento e no treino dos modelos de IA. Retenção zero aparece só em contrato Enterprise. E o plano grátis é para uso pessoal e não comercial, apesar do selo "Commercial use" impresso no cartão do plano.

> **Escolha rápida** (preços conferidos na página de planos em dezembro de 2026)
> - Testar vozes com um roteiro que não é sensível: **Free**, $0, 8.000 créditos por mês (cerca de 7 minutos) e limite de 500 caracteres por geração.
> - Publicar com fim comercial ou manter uma voz privada: **Plus**, $15/mês ou $132/ano.
> - Três pessoas na conta ou textos de até 30.000 caracteres por geração: **Pro**, $100/mês ou $900/ano.
> - Retenção zero, HIPAA com BAA ou self-hosting: **Enterprise**, sob orçamento.
>
> 👉 [Ver planos e preços atuais do Fish Audio](https://fish.audio/plan?fpr=updths)

## Todos os planos do Fish Audio, com preço e limite

| Plano | Créditos e limites principais | Preço | Para quem | Abrir |
| --- | --- | --- | --- | --- |
| Free | 8.000 créditos/mês (cerca de 7 min), 500 caracteres por geração, 3 vozes públicas, sem cartão de crédito; uso pessoal e não comercial | $0 | Ouvir as vozes e testar roteiros curtos | [Abrir plano Free](https://fish.audio/plan?fpr=updths) |
| Plus | 250.000 créditos/mês (cerca de 200 min), até 15.000 caracteres por geração, vozes públicas ilimitadas + 10 privadas + 1 profissional, Voice Design, uso comercial | $15/mês ou $11/mês no anual ($132/ano) | Criador solo que publica e precisa de voz privada | [Abrir plano Plus](https://fish.audio/plan?fpr=updths) |
| Pro | 2.000.000 créditos/mês (cerca de 1.620 min), 3 assentos, até 30.000 caracteres por geração, vozes ilimitadas e 5 profissionais | $100/mês ou $75/mês no anual ($900/ano) | Quem precisa dividir a conta e gerar textos longos | [Abrir plano Pro](https://fish.audio/plan?fpr=updths) |
| Max | 25.000.000 créditos/mês (cerca de 20.000 min), 10 assentos, 15 vozes profissionais | $749/mês ou $8.988/ano | Produção em volume, com equipe | [Abrir plano Max](https://fish.audio/plan?fpr=updths) |
| Enterprise | Retenção zero, self-hosting em VPC própria ou on-premises, HIPAA com BAA, RBAC por equipe, SSO | Sob orçamento | Dados regulados, compras corporativas | [Falar sobre o Enterprise](https://fish.audio/plan?fpr=updths) |

A página exibe a etiqueta "3 months off" para pagamento anual. Promoções mudam, então vale reconferir o valor no fechamento do pedido.

## Quem está por trás do Fish Audio

Existem três nomes de empresa em circulação. Os termos de serviço e a política de privacidade apontam para a **Hanabi AI Inc.**, de Delaware, nos Estados Unidos. A página japonesa de informações legais (a que segue a lei de transações comerciais específicas do Japão) nomeia a **39・AI合同会社**, de Tóquio, com endereço, responsável de vendas, formas de pagamento (cartão, Apple Pay, Google Pay, PayPay e pagamento em loja de conveniência) e o contato support@39-ai.com. O site corporativo e os avisos de licença dos modelos abertos usam **39 AI, Inc.**

Não há página oficial explicando a relação entre os três nomes, e isso apareceu em todas as verificações que consultei. Não é sinal de fraude: há contratos publicados, aviso legal e canais de suporte. É uma lacuna que você fecha por e-mail (support@fish.audio ou support@39-ai.com) antes de assinar um contrato anual. O site também declara mais de 8 milhões de usuários e cita HeyGen, Retell e Sanas como clientes; são números da própria empresa, sem auditoria independente.

O aviso legal japonês informa ainda que a compra não é reembolsável depois de efetuada.

## O que acontece com o texto e o áudio que você envia

- **Treino de modelo:** a interpretação dos termos feita por revisões independentes indica que conteúdo e dados de uso podem ser utilizados para desenvolver e treinar os modelos. Retenção zero só existe em contrato Enterprise, quando o texto da requisição e o áudio não são gravados em disco.
- **Onde ficam os dados:** nos Estados Unidos por padrão, em Google Cloud e Cloudflare R2. A inferência roda em nós de borda nos EUA e na Ásia-Pacífico, incluindo Tóquio.
- **Por quanto tempo:** "durante o tempo necessário", sem prazo fixo declarado.
- **Licença sobre o que você publica:** o conteúdo enviado concede ao Fish Audio uma licença royalty-free, perpétua, irrevogável, sublicenciável e de alcance mundial.
- **Exclusão:** apagar a conta pode não remover o conteúdo dos registros, e material já publicado pode continuar visível para outras pessoas.
- **Compartilhamento:** a política afirma que dados pessoais não são vendidos, mas as categorias de terceiros com quem compartilha são amplas (provedores de serviço, parceiros de publicidade, de análise e comerciais).

Na prática, guarde os arquivos originais e exporte tudo que for importante. Se o projeto exige que nada fique gravado, o caminho é o Enterprise.

👉 [Ver o que muda no Enterprise em relação aos planos self-service](https://fish.audio/plan?fpr=updths)

## O estado real da segurança e da conformidade

O Trust Center da empresa descreve políticas escritas de segurança, acesso com privilégio mínimo e autenticação multifator, criptografia em trânsito e em repouso, varredura contínua de vulnerabilidades e testes independentes de terceiros. A lista de controles inclui teste de penetração, WAF, detecção de intrusão, revisão trimestral de acessos, plano de continuidade e recuperação de desastres, checagem de antecedentes de funcionários e acordos de confidencialidade. Os subprocessadores declarados são MongoDB, RevenueCat, Cloudflare e Google Workspace. O cartão de crédito é processado pela Stripe.

Sobre SOC 2, há uma inconsistência que vale conhecer. A coluna Enterprise da página de preços menciona conformidade SOC 2; a página Enterprise diz que a auditoria SOC 2 Type II está em andamento e que o relatório será entregue sob NDA quando terminar. O Trust Center afirma que o exame é feito por uma firma de contabilidade independente e que relatórios e políticas ficam disponíveis a clientes que pedirem, também sob NDA. Enquanto a auditoria não fecha, "certificado SOC 2" não é uma frase que você consegue sustentar numa compra corporativa.

Não encontrei relato público de vazamento de grande porte no serviço hospedado. Ausência de notícia não prova que nunca houve incidente, e esse tipo de informação costuma aparecer primeiro em comunicado do próprio fornecedor.

## Clonagem de voz: onde fica a linha

- A amostra mínima é de 10 segundos. De 1 a 2 minutos de fala limpa, com um único falante, sem música e sem reverberação, melhoram a fidelidade.
- O clone nasce privado. Pela API, dá para criar o clone e reaproveitar o voice ID nas chamadas seguintes.
- A orientação oficial permite clonar a própria voz ou uma voz com autorização por escrito, com o comprovante guardado.
- A biblioteca comunitária passa de 2 milhões de vozes. Estar disponível ali não significa licença comercial.
- Uso comercial só em plano pago, e para vozes verificadas que você possui. Voz de outra pessoa baixada da biblioteca exige checagem de direitos separada, mesmo dentro de um plano pago.
- O cartão do Free exibe "Commercial use", mas o FAQ da mesma página e os termos restringem o grátis a projetos pessoais. Para trabalho de cliente, entre com o Plus.

## Quatro letras miúdas que costumam passar batido

1. **Teto de indenização:** $100 ou o valor que você pagou nos últimos 12 meses, o que for maior. Numa conta Plus anual, isso significa $132 de limite.
2. **Foro e arbitragem:** a lei aplicável é a da Califórnia, com arbitragem JAMS no condado de São Francisco como regra, renúncia a ação coletiva e prazo de um ano para processar.
3. **Suspensão sem aviso:** o Fish Audio pode suspender o uso a qualquer momento e por qualquer motivo.
4. **Cancelamento e reembolso:** não há devolução proporcional ao cancelar no meio do período. O cartão do Pro exibe "7 days money back guarantee", enquanto o aviso legal japonês diz que o pagamento não é reembolsável. Peça a confirmação por escrito antes de pagar um ano inteiro.

👉 [Assinar o Plus, onde o uso comercial é liberado](https://fish.audio/plan?fpr=updths)

## Quanto custa de verdade

O Plus sai por $15 no mensal, o equivalente a $180 em 12 meses, contra $132 no anual. São $48 de diferença, e ela só compensa se você já sabe que vai consumir os 250.000 créditos (cerca de 200 minutos) todo mês, porque **crédito não acumula**: o saldo zera a cada ciclo de cobrança.

O Pro custa $100 mensais ($1.200 por ano) ou $900 no anual, economia de $300. O Max fica em $749 mensais ou $8.988 por ano, com 25 milhões de créditos e 10 assentos.

A conta que a página de planos usa é 1 crédito por byte UTF-8 e cerca de 1.250 créditos por minuto de fala em inglês. Texto em português com acentos gasta mais bytes por palavra que o inglês, então trate a estimativa de minutos como piso, não como promessa.

Duas conversões por hora feitas por um analista independente, e não pela empresa: o Plus fica em torno de $4,50 por hora no mensal e $3,30 no anual; o Pro, $3,70 e $2,78. Com a mesma aritmética, o ElevenLabs fica na faixa de $9 a $12 por hora.

A API é cobrada separadamente da assinatura: S3 Pro a $15 por milhão de bytes UTF-8, o que a documentação estima em cerca de 12 horas de fala, além de um modelo s3-pro-free para testes sob uso justo, sem cota gratuita publicada.

## Quando o Fish Audio não é a escolha certa

- Roteiro confidencial, proposta de cliente, contrato, dado de saúde ou material sob sigilo. Sem contrato Enterprise, o conteúdo pode entrar no treino e fica retido por prazo indefinido.
- Gravação de cliente ou de terceiro sem autorização por escrito, mesmo que o áudio esteja público.
- Compra corporativa que exige relatório SOC 2 concluído antes de assinar.
- Quem precisa de suporte com SLA: os planos self-service não publicam prazo de resposta.

Nesses casos, a saída é o Enterprise ou uma ferramenta com retenção zero e auditoria já concluída.

## Como decidir em uma linha

- Só quer ouvir as vozes com um roteiro curto: **Free**.
- Vai publicar e monetizar, ou precisa de voz privada: **Plus**, no anual depois que um mês no mensal mostrar consumo real.
- Precisa de 3 assentos ou de 30.000 caracteres por geração: **Pro**.
- Precisa de retenção zero, BAA para dados de saúde ou rodar na própria VPC: **Enterprise**.

Antes de pagar, confirme duas coisas por escrito: se o seu caso permite o uso do conteúdo para treino (e, se não permite, qual cláusula cobre isso) e qual é a data de renovação com a regra de reembolso aplicada ao seu país.

👉 [Começar pelo plano Free e ouvir uma amostra antes de pagar](https://fish.audio/plan?fpr=updths)
