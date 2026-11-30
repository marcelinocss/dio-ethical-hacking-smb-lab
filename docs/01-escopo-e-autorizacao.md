
# 01 — Escopo e autorização

## Objetivo

Documentar o exercício acadêmico de segurança da informação sobre o serviço SMB, usando o Kali Linux como máquina de análise e o Metasploitable 2 como alvo de laboratório.

## Escopo do teste

- **Máquina de análise:** Kali Linux.
- **Alvo autorizado:** VM Metasploitable 2 iniciada para este exercício.
- **Serviço em estudo:** SMB, nas portas TCP 139 e 445.
- **Atividades previstas:** reconhecimento limitado do serviço, teste controlado conforme as instruções do curso e validação dos resultados com `smbclient`.

## Fora de escopo

Não serão testados sistemas, contas ou redes de terceiros, dispositivos corporativos, serviços públicos ou qualquer máquina que não seja o alvo autorizado deste laboratório.

## Condições de segurança

O Metasploitable 2 é intencionalmente vulnerável. Antes de continuar os testes, confirmar que ele está em uma rede virtual isolada e não exposto à internet. Sempre que possível, criar um snapshot para permitir a restauração da VM.

## Estado atual

A conectividade entre as máquinas foi observada. As portas TCP 139 e 445 do alvo apareceram abertas na verificação inicial. A configuração de isolamento da rede virtual ainda precisa ser confirmada. Nenhuma credencial foi testada ou validada até o momento.

## Tratamento de informações

Não incluir senhas, tokens, credenciais reais ou dados pessoais neste repositório. Se o projeto for tornado público, revisar e anonimizar endereços IP e capturas de tela.
