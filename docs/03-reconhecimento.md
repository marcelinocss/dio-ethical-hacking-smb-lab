# 03 — Reconhecimento inicial

## Objetivo

Registrar a conectividade entre as máquinas virtuais e verificar as portas SMB indicadas no exercício.

## Conectividade

Comando executado no Kali:

```bash
ping -c 3 172.16.224.110
```

Resultado observado:

```text
3 pacotes transmitidos, 3 recebidos, 0% de perda
```

O alvo respondeu às três tentativas de ping.

## Verificação das portas SMB

Comando executado no Kali:
<img width="545" height="436" alt="image" src="https://github.com/user-attachments/assets/cd8a3f81-e46a-4a93-9efe-f08929fe57a6" />


```bash
nmap -Pn -p 139,445 172.16.224.110
```

Resultado observado:

| Porta TCP | Estado | Serviço identificado pelo Nmap |
|---:|---|---|
| 139 | Aberta | `netbios-ssn` |
| 445 | Aberta | `microsoft-ds` |

## Interpretação

As observações indicam que o alvo estava acessível pela rede e que as portas TCP 139 e 445 estavam abertas no momento da verificação.

Esses resultados não confirmam credenciais válidas, acesso a compartilhamentos ou comprometimento do alvo.

## Limitações e próxima etapa

A verificação foi limitada ao ping e às portas TCP 139 e 445. Ainda não foram executados o teste controlado com Medusa nem a validação com `smbclient`.

Antes de prosseguir, confirmar e registrar que o Metasploitable 2 está conectado a uma rede virtual isolada.
