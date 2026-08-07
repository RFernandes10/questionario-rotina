# Questionário — Mapeamento da rotina documental

![Mapeamento da rotina documental](tela.png)

Formulário estático para mapear, com precisão, o fluxo real de documentos de um escritório de contabilidade: como os documentos chegam, circulam, custam tempo e causam dor. Não existe resposta errada — quanto mais real a resposta, melhor.

Publicado via GitHub Pages: https://rfernandes10.github.io/questionario-rotina/

## Como funciona

1. O respondente (ex.: Presidente, Diretor) abre o link e preenche o questionário (Blocos A–J).
2. No fim, toca em **"Copiar respostas para o WhatsApp"**.
3. As respostas são copiadas prontas e o WhatsApp abre já com o chat do destinatário;
   o respondente cola o texto e envia.
4. Nada sai do aparelho além do texto que a pessoa decide mandar — sem servidor, e-mail ou banco de dados.

## Estrutura do arquivo

Tudo está em `index.html` (HTML + CSS + JS em um único arquivo). Destaques:

- **Blocos A–I:** perguntas diagnósticas sobre o escritório, inventário de documentos, fluxo, tempo de mão de obra, erros, caça a documentos, prazos e ferramentas.
- **Bloco J:** quem decide e o tamanho do problema (gasto atual, disposição a pagar, intenção de assinar).
- **Métricas automáticas** (Bloco D): cruza horas/dia, % de digitação e documentos/dia para estimar min por documento, horas/mês e custo mensal.
- **Aba "Ver respostas"**: consulta o que foi salvo localmente no navegador.

## Como publicar (GitHub Pages)

1. Suba/edite o `index.html` na branch `main`.
2. O Pages publica automaticamente em:
   `https://rfernandes10.github.io/questionario-rotina/`
3. (configuração já feita) Pages ativado na API a partir da branch `main`, raiz `/`.

## Configuração do destino do WhatsApp

No topo do `<script>` no `index.html`, a constante controla o número de destino:

```js
const DESTINO_WA = '5521972657221'; // número com DDI+DDD, só dígitos
```

- Vazio → abre o WhatsApp e a pessoa escolhe com quem falar.
- Preenchido → abre direto no chat desse número.
