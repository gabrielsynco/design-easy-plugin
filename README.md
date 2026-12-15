# Design Easy para o Claude

Liga o Claude à sua conta do Design Easy. As marcas, os arquivos, os aprendizados e as peças ficam no seu painel em https://designeasy.com.br.

O plugin traz duas coisas: o conector do Design Easy, já configurado, e a habilidade `criar-pecas`, que faz o Claude ler o método e a marca antes de desenhar. O método fica no servidor do Design Easy, então as melhorias chegam sem atualizar o plugin.

## Instalar no Claude Code

```
/plugin marketplace add gabrielsynco/design-easy-plugin
/plugin install design-easy@design-easy
```

Depois, em `/mcp`, entre com a sua conta do Design Easy. Se você já adicionou o Design Easy como conector no claude.ai, ele já aparece no Claude Code, e o plugin acrescenta a habilidade.

## Acesso

O plugin é gratuito. O que o Claude pode fazer segue a sua conta e o plano do seu ambiente no Design Easy: sem um plano que permita criar, o Claude recebe o aviso e nada é feito. O uso do Claude conta no seu próprio plano do Claude.
