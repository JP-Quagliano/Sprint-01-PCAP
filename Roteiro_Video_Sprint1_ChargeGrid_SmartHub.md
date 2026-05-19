# Roteiro do Vídeo — Sprint 1 GoodWe Challenge
## ChargeGrid SmartHub — Apresentação em 6 Partes

**Duração total prevista:** ~4min50s (com 10s de buffer para handoffs)
**Tempo por integrante:** ~48 segundos · ~115 a 130 palavras
**Ritmo de fala recomendado:** ~145 palavras por minuto (natural, sem pressa)

Os slides estão na ordem exata do deck. Cada apresentador só avança "próximo" — nenhum pulo, nenhum retorno.

---

## Pessoa 1 — Abertura e Contexto
**Tempo:** 00:00 – 00:48
**Slides:** 1 (Capa) → 2 (Residencial vs Comercial) → 3 (Contexto GoodWe)
**Critérios cobertos:** Análise do contexto e compreensão do desafio (25 pts)

### Fala
> "Estamos no Challenge ChargeGrid da GoodWe — empresa global de energia renovável, com 100 gigawatts instalados em mais de 100 países e liderança em inversores híbridos. A GoodWe já domina o ambiente residencial: um usuário, consumo previsível, baixa disputa por potência. O desafio que recebemos é levar a recarga veicular pro ambiente comercial, onde tudo muda — fila, pico de demanda, cobrança, múltiplos usuários e operação contínua. O problema central não é fabricar mais carregadores. É orquestrar uma operação. E é exatamente isso que a nossa solução, o ChargeGrid SmartHub, resolve."

### Pontos-chave para gravação
- Dicção firme nos números 100 GW e mais de 100 países — credibilidade vem dos números
- Pausa marcada antes da frase "não é fabricar mais carregadores"
- Termina olhando para a câmera, deixando a tese armada para a próxima pessoa

---

## Pessoa 2 — Tese e Pensamento Computacional
**Tempo:** 00:48 – 01:38
**Slides:** 4 (Tese) → 5 (Pensamento Computacional)
**Critérios cobertos:** Pensamento Computacional (15 pts) + ponte estratégica para soluções

### Fala
> "Antes da solução, mostro como pensamos. Aplicamos pensamento computacional em quatro etapas. Decomposição: separamos o desafio em energia, protocolos, cobrança, usuário e inteligência artificial. Reconhecimento de padrões: identificamos os pontos que se repetem — pico de demanda em horários previsíveis, ociosidade dos carregadores, falhas de comunicação entre dispositivos e consumo recorrente por perfil de local. Abstração: toda recarga, qualquer carregador, qualquer usuário, vira uma sessão com kWh, tempo, status e valor. Algoritmo: ler dados, calcular potência disponível, priorizar, cobrar e registrar. Essa lógica é o esqueleto do produto que apresentamos a seguir."

### Pontos-chave para gravação
- Os quatro verbos do pensamento computacional precisam aparecer com nitidez: decompor, padrões, abstrair, algoritmo
- Ritmo escalonado: cada etapa em uma respiração separada
- "Esqueleto do produto" é a ponte natural para a Pessoa 3

---

## Pessoa 3 — Pilar 1 e Pilar 2
**Tempo:** 01:38 – 02:28
**Slides:** 6 (Controle de demanda) → 7 (Protocolos abertos)
**Critérios cobertos:** Identificação de problemas + Proposição de soluções (parte 1)

### Fala
> "O SmartHub se apoia em quatro pilares. Pilar um, controle de demanda. Problema: vários veículos carregando ao mesmo tempo geram um pico que derruba a rede. Solução: algoritmo de balanceamento que libera potência conforme o limite contratado menos o consumo do prédio menos margem de segurança. Impacto: mais carregadores instalados sem obra elétrica e menos risco de queda. Pilar dois, protocolos abertos. Problema: equipamentos de fabricantes diferentes não conversam entre si, criando ilhas técnicas. Solução: um adapter que traduz Modbus, RFID e SEMS+, com OCPP previsto pra fase futura. Impacto: a operação cresce sem ficar refém de um único protocolo."

### Pontos-chave para gravação
- Estrutura Problema → Solução → Impacto explícita verbalmente — é o que vale ponto
- "Modbus, RFID e SEMS+" lê pausado, siglas precisam soar
- Não exagerar no entusiasmo; o conteúdo já é forte

---

## Pessoa 4 — Pilar 3 e Pilar 4
**Tempo:** 02:28 – 03:18
**Slides:** 8 (Tarifação e pagamento) → 9 (IA aplicada)
**Critérios cobertos:** Identificação de problemas + Proposição de soluções (parte 2)

### Fala
> "Pilar três, tarifação e pagamento. Problema: sem cobrança automatizada, o carregador é só custo operacional, nunca receita. Solução: QR Code no ponto de recarga, pagamento via Pix, cartão ou conta digital, sessão registrada com kWh, tempo e status, e taxa de ociosidade pra forçar rotatividade da vaga. Impacto: a recarga vira serviço mensurável, rastreável e cobrável. Pilar quatro, inteligência artificial aplicada. Problema: sem dados confiáveis, decisão automática vira chute caro. Solução: o MVP opera por regras claras, e a IA entra quando há histórico — prevendo picos, otimizando potência e ajustando tarifa dinâmica. Impacto: eficiência operacional que cresce junto com o uso do sistema."

### Pontos-chave para gravação
- Mesmo padrão da Pessoa 3 — Problema → Solução → Impacto dito em voz alta
- "Decisão automática vira chute caro" é a frase que precisa cair bem — pausa antes
- "Cresce junto com o uso do sistema" — entoação ascendente, vende escalabilidade

---

## Pessoa 5 — Arquitetura e Experiência do Produto
**Tempo:** 03:18 – 04:08
**Slides:** 10 (SmartHub orquestrador) → 11 (Arquitetura em camadas) → 12 (UX Usuário e Gestor)
**Critérios cobertos:** Proposição de soluções — aplicabilidade, coerência e inovação

### Fala
> "Os quatro pilares se conectam num orquestrador único — o SmartHub — que recebe dados de carregadores, medidor e usuários, e devolve pagamento, dashboard e IA. A arquitetura é em quatro camadas: infraestrutura física na base, conectividade no meio, software SmartHub centralizando sessões e regras, e IA operacional no topo. Pra quem carrega o carro, é simples: escaneia o QR Code, vê preço, paga, acompanha a recarga e recebe o recibo. Pro gestor, é uma operação completa: monitora potência em tempo real, audita sessões, recebe alertas e planeja expansão com dado real. Simples por fora, robusto por dentro."

### Pontos-chave para gravação
- Os três slides vêm em sequência rápida — pratique a transição
- "Simples por fora, robusto por dentro" é frase de encerramento — pausa marcada depois
- Entonação calma; este é o trecho mais técnico, não pode soar atropelado

---

## Pessoa 6 — Disciplina, Roadmap e Conclusão
**Tempo:** 04:08 – 04:55
**Slides:** 13 (Evolução por fases) → 14 (Roadmap MVP) → 15 (Conclusão)
**Critérios cobertos:** Inovação, aplicabilidade e Comunicação (10 pts)

### Fala
> "A entrega é por fases pra provar valor cedo. Fase um, fundação operacional: MVP com sessão, cobrança e controle de demanda. Fase dois, integração ampliada: suporte OCPP e operação multiunidade. Fase três, inteligência madura: IA com previsão por histórico real. No tempo concreto: zero a 30 dias o cadastro e o QR Code, de 30 a 60 o pagamento e a regra de demanda, de 60 a 90 a IA preditiva, acima de 90 a escala multiunidade. Em resumo, o ChargeGrid SmartHub coloca uma camada de inteligência sobre o hardware GoodWe que transforma recarga em operação comercial mensurável. Energia vira estratégia quando cada recarga vira dado. Obrigado."

### Pontos-chave para gravação
- Os três slides em sequência: Evolução → Roadmap → Conclusão (uma narrativa só de "como cresce e como termina")
- Os intervalos de tempo (zero a 30, 30 a 60, 60 a 90, 90+) dão ritmo cadenciado
- "Energia vira estratégia quando cada recarga vira dado" — pausa antes, olhar firme, pausa depois
- "Obrigado" curto e seco, sem ênfase exagerada

---

## Ordem Final dos Slides (15 slides)

| # | Slide | Responsável | Critério principal |
|---|---|---|---|
| 1 | Capa — ChargeGrid SmartHub | Pessoa 1 | Contexto |
| 2 | Residencial é simples. Comercial é sistema. | Pessoa 1 | Contexto |
| 3 | Contexto institucional GoodWe | Pessoa 1 | Contexto |
| 4 | Tese — O desafio é orquestrar | Pessoa 2 | Ponte conceitual |
| 5 | Pensamento Computacional aplicado | Pessoa 2 | PC (15 pts) |
| 6 | Pilar 1 — Controle de demanda | Pessoa 3 | Problemas + Soluções |
| 7 | Pilar 2 — Protocolos abertos | Pessoa 3 | Problemas + Soluções |
| 8 | Pilar 3 — Tarifação e pagamento | Pessoa 4 | Problemas + Soluções |
| 9 | Pilar 4 — IA aplicada | Pessoa 4 | Problemas + Soluções |
| 10 | SmartHub orquestrador | Pessoa 5 | Aplicabilidade |
| 11 | Arquitetura em 4 camadas | Pessoa 5 | Aplicabilidade |
| 12 | Experiência: Usuário e Gestor | Pessoa 5 | Aplicabilidade |
| 13 | Evolução por fases | Pessoa 6 | Inovação |
| 14 | Roadmap MVP | Pessoa 6 | Aplicabilidade |
| 15 | Conclusão — Energia vira estratégia | Pessoa 6 | Comunicação |

---

## Distribuição de Pontos da Rubrica por Pessoa

| Pessoa | Trecho | Pontos da rubrica cobertos |
|---|---|---|
| 1 | Abertura e Contexto | Até 25 pts (Análise do contexto) |
| 2 | Tese + Pensamento Computacional | Até 15 pts (Pensamento Computacional) |
| 3 | Pilares 1 e 2 (Problema/Solução/Impacto) | ~12,5 pts (Problemas) + ~12,5 pts (Soluções) |
| 4 | Pilares 3 e 4 (Problema/Solução/Impacto) | ~12,5 pts (Problemas) + ~12,5 pts (Soluções) |
| 5 | Arquitetura e UX | Aplicabilidade e coerência (parte dos 25 pts de Soluções) |
| 6 | Disciplina + Roadmap + Conclusão | Inovação (parte dos 25 pts de Soluções) + 10 pts (Comunicação) |

**Cobertura total prevista: 100/100** se cada pessoa cumprir o tempo, a estrutura e a clareza do trecho.

---

## Checklist Final de Entrega (.zip)

- [ ] `documentacao.pdf` — documento de pesquisa (introdução, contexto, análise dos 4 pilares com Problema/Solução/Impacto, conclusão)
- [ ] `apresentacao.pdf` — o PDF que acompanha esta entrega
- [ ] `video.txt` — arquivo de texto contendo somente o link do YouTube (modo não listado)
- [ ] Nome do .zip: `Sprint1_GoodWe_NomeDaEquipe.zip`
- [ ] Vídeo do YouTube em modo "não listado"
- [ ] Duração final do vídeo confirmada abaixo de 5min00s

---

## Recomendações Finais

**Ensaiem cronometrando.** 115 a 130 palavras em 48 segundos é factível em ritmo natural, mas só se a fala não for decorada. Quem estourar 55s na primeira tentativa, corte uma frase do próprio bloco.

**Quem fica com Pessoa 2 e Pessoa 6 precisa ser quem fala melhor do grupo.** Pessoa 2 carrega 15 pts inteiros de Pensamento Computacional num bloco denso. Pessoa 6 fecha o vídeo com a frase de impacto — se falar sem convicção, mata o efeito acumulado.

**O `documentacao.pdf` ainda não foi feito.** Esta entrega cobre roteiro e apresentação. O PDF de pesquisa exigido pela rubrica é um arquivo separado, com introdução, análise dos 4 pilares e conclusão. Sem ele, perde-se nota em "Comunicação e organização".
