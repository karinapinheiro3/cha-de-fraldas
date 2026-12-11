# Chá de Fraldas à Distância

Página interativa para família e amigos participarem do chá de fraldas de onde estiverem.
Meta da primeira versão: **18/12/2026**.

> Repositório público: nunca incluir chave Pix, IBAN, telefone, morada, fotos, nomes reais ou chaves secretas.

## 1. Problema e solução
A família está dividida entre vários países. Fuso, câmbio, custo e costumes dificultam um chá tradicional, e comprar pacotes de fraldas pela lista da Amazon fica caro para quem está no Brasil.
A solução é uma história interativa em que cada pessoa participa e presenteia do jeito que puder, simples o bastante para um idoso.

## 2. Jornada do convidado
1. Escolher idioma: pt-BR, pt-PT, espanhol ou inglês.
2. “Viver a história” ou “Ir direto ao presente”. Música só após o toque, com botão de silenciar.
3. Capítulos: a chegada do bebê e a distância.
4. Caminho até a mochila: jogo da memória, palpite de data e peso + quiz de 3 perguntas, ou ir direto.
5. Mochila: ver o saldo de cada item e escolher a quantidade.
6. Presentear: Pix, Bizum, transferência ou Amazon.es.
7. Estrela: nome, parentesco e foto na árvore do carinho; mensagem ao bebê.
8. Certificado: só com todos os desafios concluídos e pelo menos um carinho.

## 3. Requisitos

### Acesso (sem senha)
| Caminho | Aprovação | Observação |
| --- | --- | --- |
| Link pessoal | Já aprovado | Criado no painel; pode ser cancelado |
| Google | Manual | |
| Email com link de acesso | Manual | Precisa de serviço de envio próprio |
| Sem entrar | Não precisa | Joga e abre a Amazon; sem carinhos nem dados de pagamento |

Quem aguarda aprovação já pode jogar. Facebook fica para depois.

### Carinhos
- Cada jogo, mensagem, estrela ou presente vale 1, seja qual for o valor.
- O botão “dar carinho” conta uma vez por dia.
- Em público não há posições nem valores. Valores só no painel.

### Mochila
- Campos: nome, valor por unidade (€), quantidade desejada, link da Amazon.es, foto, categoria, prioridade, visível/oculto.
- A reserva baixa o saldo; sem confirmação em 7 dias, volta.
- Não permitir reservar mais do que o saldo.
- Ocultar tira o item da página sem apagar os presentes já registados nele.

### Presentear
1. Escolher a forma. 2. Ver os dados e o nome do titular. 3. Informar o que enviou ou comprou. 4. Os pais confirmam no painel.
Sem processamento de pagamentos, sem dados de cartão, sem link de afiliado.

### Painel
Convidados e aprovações, links pessoais, itens, presentes, valores, moderação de mensagens e fotos.

### Privacidade e segurança
- Regras de acesso (RLS) em todas as tabelas desde o início.
- A chave `service_role` nunca vai para o código nem para a IA.
- Pedir o mínimo; consentimento separado para aparecer em público; opção de apagar.
- Fotos e mensagens só aparecem depois de aprovadas.
- Seguir o RGPD; apagar o que não for necessário até março.

## 4. Tecnologia
- Página: GitHub Pages (repositório público, plano gratuito).
- Dados, login, fotos: Supabase (plano gratuito).
- Gestão: GitHub Projects, uma issue por tarefa.
- Código: Free Claude Code com modelo da NVIDIA.
- Domínio próprio: opcional.

## 5. Já feito
- [x] Problema e ideia reescritos
- [x] Pesquisa de soluções existentes (há listas e convites; não encontrámos a combinação desejada)
- [x] Protótipo de demonstração de convite (não é o produto final)
- [x] Jornada, carinhos e formas de presentear definidos
- [x] Formas de acesso aprovadas
- [x] Campos da mochila definidos
- [x] Tecnologia, hospedagem e gestão escolhidas

Ainda não há código do produto final.

## 6. Cronograma
| Data | Entrega | Tarefas |
| --- | --- | --- |
| 12/12 | Repositório, quadro, Supabase | T01–T04 |
| 13/12 | Banco e regras | T05–T06 |
| 14/12 | Acesso, idiomas, capítulos | T07–T11 |
| 15/12 | Mochila | T12–T14 |
| 16/12 | Presentear, estrela, mensagens | T15–T18 |
| 17/12 | Jogo, quiz, certificado, painel | T19–T25 |
| 18/12 | Testes e publicação | T26–T28 |

## 7. Riscos
| Risco | Resposta |
| --- | --- |
| Prazo curto | Cortar primeiro certificado e jogo; manter mochila, pagamentos e segurança |
| IA falhar em tarefas grandes | Uma tarefa por vez, testar e fazer commit |
| Google bloquear login no navegador do WhatsApp | Testar; oferecer link pessoal |
| Dado pessoal no repositório | Rever antes de cada commit; usar dados fictícios |

## 8. Depois (janeiro em diante)
Áudio no mural, livro de memórias, fotos ou vídeos aos 25/50/100%, agradecimentos prontos, mais jogos, login com Facebook e anúncio do nascimento.

## 9. Em aberto
- Qual modelo da NVIDIA usar?
- Quais itens já temos e ficam fora da mochila?
