# 04 — Metodologia do teste controlado

## Objetivo

Documentar o teste de autenticação SMB previsto na atividade, limitado ao Metasploitable 2 do laboratório.

## Ambiente e autorização

O teste será realizado a partir do Kali Linux contra a VM Metasploitable 2, sob meu controle e autorização. A configuração de rede das VMs foi conferida e está adequada ao laboratório isolado.

- Modo de rede no VirtualBox: preencher com o modo configurado.
- Nome da rede virtual: preencher, se aplicável.
- Snapshot anterior ao teste: preencher após confirmar se foi criado.

## Limites

- Alvo exclusivo: `172.16.224.110`.
- Serviço: SMB, portas TCP 139 e 445.
- O teste será pequeno e limitado às listas preparadas para a atividade.
- Não usar listas extensas nem testar outros sistemas.
- Não registrar senhas ou credenciais válidas neste repositório.

## Procedimento

1. Registrar as ferramentas e versões utilizadas.
2. Criar listas pequenas e específicas para o exercício.
3. Executar o teste conforme as instruções da atividade, mantendo baixo o número de tentativas paralelas.
4. Registrar a saída relevante, ocultando qualquer senha.
5. Se houver resultado positivo, validar manualmente com `smbclient`.
6. Documentar separadamente o resultado da ferramenta e o resultado da validação.

## Resultados

Pendente. Nenhum teste com Medusa foi executado até o momento.

## Observação

Uma mensagem de sucesso do Medusa, isoladamente, não será tratada como confirmação final. A validação com `smbclient` e a análise do acesso observado serão registradas em `docs/05-resultados-e-validacao.md`.
