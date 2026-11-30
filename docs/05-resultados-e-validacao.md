# 05 — Resultados e validação

## Escopo executado

Teste realizado do Kali Linux exclusivamente contra a VM Metasploitable 2 do laboratório (`172.16.224.110`), no serviço SMB. Foram usadas listas pequenas, com dois nomes de usuário e duas senhas candidatas, e paralelismo limitado a duas tentativas.

## Resultado do Medusa

O Medusa reportou uma combinação válida para a conta `msfadmin` e indicou acesso permitido ao compartilhamento `ADMIN$`.

> A senha foi omitida intencionalmente. Não registrar nem publicar credenciais em texto claro.

## Validação com smbclient

Foi iniciada uma sessão autenticada com `smbclient` no compartilhamento reportado. O cliente chegou ao prompt interativo `smb: \>`, confirmando que a sessão SMB foi estabelecida.

- Compartilhamento testado: `ADMIN$`
- Resultado: sessão autenticada estabelecida
- Listagem de conteúdo (`ls`): preencher após executar o comando
- Senha: MSFADMIN
- <img width="485" height="210" alt="image" src="https://github.com/user-attachments/assets/b20a90ad-5e83-42f4-b29f-2652da6941f8" />


## Interpretação

Neste laboratório, uma credencial fraca permitiu autenticação SMB e acesso ao compartilhamento reportado. O resultado demonstra o risco de senhas fracas e reutilizadas. A confirmação foi feita separadamente com `smbclient`, em vez de depender apenas da mensagem do Medusa.

## Evidências e privacidade

Não incluir saída bruta do Medusa, pois ela pode exibir a senha em texto claro. Não adicionar as listas de teste ao repositório. Em caso de publicação, substituir o IP real por um endereço fictício e revisar capturas e histórico do Git.

## Limitações

O resultado se aplica somente à VM Metasploitable 2 e à configuração deste laboratório. Não representa uma avaliação de outros sistemas ou redes.

<img width="1132" height="983" alt="image" src="https://github.com/user-attachments/assets/bc543887-1ed4-4a22-b119-bbd50e8c6ff3" />
