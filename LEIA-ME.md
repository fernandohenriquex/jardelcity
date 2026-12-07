# Radar da Câmara de Jardinópolis

Site que mostra, só com dados oficiais da Câmara (SAPL), presença, propostas e votos de cada vereador.

## Como funciona
Todo dia às 03h17 (Brasília) o robô (`.github/workflows/atualizar.yml`):
1. baixa os dados na API da Câmara (`coletar.py`);
2. confere se vieram completos e coerentes (`validar.py`);
3. **se passou**: guarda os dados em `dados/`, gera o site (`gerar.py`) e publica;
4. **se só a comparação com a versão anterior falhou** (algum dado sumiu ou cresceu demais, mas os dados são coerentes): publica mesmo assim, com um aviso no topo do site dizendo o que está incompleto;
5. **se falhou num teste de coerência** (dados vazios, datas no futuro, ids repetidos...): não publica. O site continua com a última versão boa.

O `validar.py` sai com código 0 (pode publicar — inclusive quando só a comparação falhou, caso em que publica com aviso, deixando `aviso.txt` na pasta dos dados novos) ou 1 (falha de coerência: não publica). Os testes de coerência nunca são pulados — nem com `forcar`.

Em qualquer caso, a branch `status` recebe o relatório da execução (`resultado.md`, `verificacao.txt`, `coleta.txt`, `explorar.txt`).

## Ligar a publicação (uma vez)
Settings > Pages > Source: **GitHub Actions**.

## Rodar na hora
Actions > "Atualizar e publicar o site" > Run workflow. A opção `forcar` aceita uma mudança grande nos números; ela nunca pula os testes de coerência.

## Ajustes
- `config.json`: cidade, endereço do SAPL, data inicial, lugares extras e limites (`validacao`).
- `regras.py`: regra única de classificação das propostas.
- `testes/teste_validar.py`: prova que dados ruins são bloqueados.

## Fotos dos vereadores
A coleta guarda a URL da foto oficial do SAPL (campo `fotografia`, só a URL — nunca e-mail ou telefone) e o crachá usa essa foto. Se um vereador não tiver foto oficial, dá pra colocar um arquivo na pasta `fotos/`, com o número do vereador no SAPL como nome (ex.: `fotos/5.jpg`, `.png` ou `.webp`; o número aparece em `.../parlamentar/5`). Sem foto, o crachá usa as iniciais. Use só fotos que você tem direito de publicar.

## Seções do site
- **Novidades da semana**: propostas, sessões e votações dos últimos 7 dias com dados conferidos (a referência é a data mais recente dos dados, não o dia em que o site é gerado).
- **Evolução por mês**: propostas por mês e presença média registrada por mês.
- **Compartilhar no WhatsApp**: botão no crachá de cada vereador e nos pedidos repetidos de uma rua, com um resumo pronto para enviar.
