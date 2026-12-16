# Design Easy para o Claude

Liga o Claude à sua conta do Design Easy. As marcas, os arquivos, os aprendizados e as peças ficam no seu painel em https://designeasy.com.br.

O plugin traz duas coisas: o conector do Design Easy, já configurado, e a habilidade `criar-pecas`, que faz o Claude ler o método e a marca antes de desenhar. O método fica no servidor do Design Easy, então as melhorias chegam sem atualizar o plugin.

## Instalar no Claude Code

No terminal:

```
claude plugin marketplace add gabrielsynco/design-easy-plugin
claude plugin install design-easy@design-easy
claude mcp login plugin:design-easy:design-easy
```

O último comando abre o navegador. Entre com a sua conta Google (no primeiro acesso, a conta do Design Easy é criada na hora) e clique em **Permitir**. A conexão vale para todas as pastas e conversas do Claude Code, e o acesso se renova sozinho. Para conferir, `claude mcp list` mostra o Design Easy como conectado.

Dentro do Claude Code, o caminho é o mesmo: `/plugin marketplace add gabrielsynco/design-easy-plugin`, `/plugin install design-easy@design-easy` e depois `/mcp`, escolhendo `plugin:design-easy:design-easy`.

Conta nova ainda não tem ambiente, que é onde ficam as marcas. Crie o primeiro em https://designeasy.com.br/novo-ambiente. Até lá, o Claude avisa isso quando você pedir uma peça.

Se você também conectou o Design Easy no claude.ai, o Claude Code usa só um dos dois, porque eles apontam para o mesmo endereço: no terminal vale o do plugin, e na extensão do VS Code vale o do claude.ai. Os dois dão o mesmo acesso.

## Atualizar e desconectar

Para atualizar o plugin, rode `claude plugin marketplace update design-easy` e `claude plugin update design-easy@design-easy`, e abra uma conversa nova.

Para desconectar a sua conta, rode `claude mcp logout plugin:design-easy:design-easy`.

## Acesso

O plugin é gratuito. O que o Claude pode fazer segue a sua conta e o plano do seu ambiente no Design Easy: sem um plano que permita criar, o Claude recebe o aviso e nada é feito. O uso do Claude conta no seu próprio plano do Claude.

## Privacidade e termos

O plugin conecta o Claude ao servidor do Design Easy em `https://designeasy.com.br/mcp`. O que o Design Easy guarda e como você pede a exclusão está na [política de privacidade](https://designeasy.com.br/privacidade). O uso segue os [termos de uso](https://designeasy.com.br/termos).
