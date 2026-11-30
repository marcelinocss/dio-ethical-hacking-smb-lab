# DIO | Laboratório de Auditoria SMB com Kali Linux

> Projeto acadêmico de segurança ofensiva em ambiente virtual controlado.  
> **Escopo exclusivo:** máquinas virtuais próprias, configuradas para fins de aprendizagem.

## Visão geral

Este projeto documenta um laboratório de Ethical Hacking voltado à compreensão dos riscos de autenticação fraca em serviços SMB. O exercício utiliza o Kali Linux como máquina de análise e o Metasploitable 2 como alvo deliberadamente vulnerável.

O foco é registrar o processo de forma reproduzível e responsável: preparação do ambiente, reconhecimento do serviço, teste controlado com Medusa, validação com `smbclient`, análise dos resultados e recomendações defensivas.

## Objetivos de aprendizagem

- Compreender a função do serviço SMB e sua superfície de exposição.
- Observar como credenciais fracas podem ser submetidas a tentativas automatizadas.
- Documentar a metodologia e as evidências sem expor segredos.
- Diferenciar uma tentativa reportada pela ferramenta de um acesso efetivamente validado.
- Relacionar os achados a medidas de defesa e redução de risco.

## Escopo e autorização

Todos os testes deste repositório estão limitados às máquinas virtuais do laboratório, sob controle e autorização do autor.

**Fora de escopo:** redes públicas, sistemas de terceiros, contas reais, dispositivos corporativos e qualquer alvo sem autorização explícita.

O Metasploitable 2 é intencionalmente vulnerável. Deve permanecer em uma rede virtual isolada e não deve ser exposto à internet.

## Topologia do laboratório

| Função | Sistema | Endereço observado |
|---|---|---|
| Máquina de análise | Kali Linux | `172.16.224.108/24` |
| Máquina-alvo | Metasploitable 2 | `172.16.224.110` |

> **Privacidade:** antes de tornar este repositório público, substitua os endereços reais por valores fictícios e revise capturas de tela e arquivos em busca de dados pessoais ou informações sensíveis.

## Estado atual

- [x] Kali Linux configurado como máquina de análise.
- [x] Metasploitable 2 iniciado como alvo do laboratório.
- [x] Conectividade ICMP observada entre as máquinas.
- [x] Portas TCP 139 e 445 identificadas como abertas no alvo.
- [ ] Registrar a metodologia final e as listas de teste autorizadas.
- [ ] Executar o teste controlado solicitado pela atividade.
- [ ] Validar o resultado com `smbclient`.
- [ ] Concluir a análise e as recomendações defensivas.

**Resultado preliminar de conectividade:** o ping recebeu duas respostas antes de ser interrompido manualmente. A verificação registrada identificou as portas TCP 139 e 445 como abertas. Isso confirma conectividade e exposição do serviço, mas **não confirma autenticação nem acesso a compartilhamentos**.

## Metodologia

1. Definir e registrar o escopo autorizado.
2. Confirmar que as máquinas estão em uma rede virtual de laboratório.
3. Verificar conectividade e disponibilidade do serviço SMB.
4. Executar somente o teste de credenciais controlado previsto na atividade.
5. Validar qualquer credencial reportada de forma independente com `smbclient`.
6. Registrar resultados, limitações e evidências.
7. Propor medidas de mitigação.

## Ferramentas

- Kali Linux
- Metasploitable 2
- Nmap
- Medusa
- smbclient
- Git / GitLab

As versões exatas das ferramentas e a configuração das VMs serão registradas durante a execução.

## Resultados

Os resultados de autenticação e validação serão documentados aqui após a execução. Nenhuma credencial, senha ou token deve ser incluído neste repositório.

| Etapa | Resultado | Evidência |
|---|---|---|
| Conectividade ICMP | Duas respostas recebidas; teste interrompido manualmente | A registrar |
| Portas SMB | TCP 139 e 445 abertas | A registrar |
| Teste controlado com Medusa | Pendente | Pendente |
| Validação com smbclient | Pendente | Pendente |

## Análise defensiva

Os resultados finais serão relacionados a medidas como:

- uso de senhas fortes e únicas;
- bloqueio ou limitação de tentativas repetidas;
- monitoramento e revisão de logs de autenticação;
- restrição do SMB às redes e sistemas que realmente precisam dele;
- desativação de versões e serviços legados quando possível;
- aplicação de atualizações e revisão periódica de permissões.

MFA é uma camada importante, mas não substitui controles específicos para serviços SMB e protocolos legados.

## Estrutura planejada

```text
.
├── README.md
├── docs/
│   ├── 01-escopo-e-autorizacao.md
│   ├── 02-ambiente-e-topologia.md
│   ├── 03-reconhecimento.md
│   ├── 04-metodologia.md
│   ├── 05-resultados-e-validacao.md
│   └── 06-analise-e-mitigacoes.md
└── evidencias/
    └── README.md
