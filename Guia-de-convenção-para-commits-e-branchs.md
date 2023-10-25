# Padrões de Criação de Branches e Commits

## Padrões de Criação de Branches

Ao criar novos branches para o desenvolvimento de funcionalidades ou correções, siga o padrão a seguir:

- Use o formato: `feature/<breve-descricao-da-funcionalidade>` para novas funcionalidades ou `fix/<breve-descricao-do-conserto>` para correções.
- Certifique-se de fornecer descrições claras e concisas da funcionalidade ou correção no nome do branch.
- Evite o uso de espaços em branco e caracteres especiais no nome do branch.

Exemplo:
> git checkout -b feature/estrutura-autenticacao



## Padrões de Commits

Ao fazer commits no repositório, siga as diretrizes abaixo para garantir uma história de commits clara e organizada:

- Use verbos no imperativo para descrever suas alterações (por exemplo, "Adiciona funcionalidade" em vez de "Adicionando" ou "Adicionado").
- Limite a primeira linha a 50 caracteres e inicie com letra maiúscula.
- Forneça uma descrição detalhada do que foi alterado no corpo do commit, se necessário.
- Use a mensagem do commit para explicar o "o que" e o "porquê" da mudança, não o "como".

Exemplo:
>git commit -m "Adiciona estrutura inicial de autenticação

Ao aderir a esses padrões, garantimos consistência e clareza em nosso fluxo de trabalho de desenvolvimento.



