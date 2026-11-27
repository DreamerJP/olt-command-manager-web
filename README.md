# OLT Manager Web

Monta comandos de OLT a partir de um formulário: escolhe o equipamento e a ação, preenche os campos e copia o script pronto para colar no terminal.

**Abrir:** https://dreamerjp.github.io/olt-command-manager-web/

## O que faz

- Consulta, ativação, atualização e remoção de ONU em OLTs Huawei MA5800, ZTE C300 e C600 e Fiberhome AN5516.
- Assistente de ativação de ONU em passos: cola o resultado da busca da OLT, escolhe o serviço do cliente e recebe o script completo.
- A posição colada como `1/2/3:10` ou `1-2-3-10` preenche placa, porta, PON e número da ONU sozinha.
- Confere os campos enquanto digita e marca número de série, MAC, posição ou ID em formato errado.
- Remoção em lote: cola um log, uma tabela ou um e-mail e recebe o script de remoção só das ONUs válidas.
- Funciona no celular e pode ser instalado como aplicativo.

## Rodar

Abrir o `index.html` no navegador. Não precisa instalar nada.

## Adaptar para outro provedor

Os comandos seguem a configuração de um provedor (perfis, VLANs e nomes das OLTs). Para outro, basta editar `olt_commands.js`.

Continuação do [OLT Command Manager](https://github.com/DreamerJP/olt-command-manager), versão desktop em Python.
