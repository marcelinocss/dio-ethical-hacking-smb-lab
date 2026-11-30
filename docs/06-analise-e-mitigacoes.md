# 06 — Análise e mitigações

## Achado

No ambiente controlado, o teste identificou uma credencial fraca que permitiu estabelecer uma sessão SMB autenticada no compartilhamento reportado. O acesso foi validado separadamente com `smbclient`.

A evidência demonstra o risco de credenciais fracas em um serviço de rede exposto. Ela não representa uma avaliação de sistemas reais ou de terceiros.

## Riscos observados

- Senhas fracas ou padrão podem ser adivinhadas por tentativas automatizadas.
- Uma conta autenticada pode ter acesso a recursos além do necessário, conforme suas permissões.
- Serviços SMB expostos a redes desnecessárias ampliam a superfície de ataque.
- Uma senha exibida em logs ou capturas pode ser reutilizada se publicada ou compartilhada sem cuidado.

## Recomendações defensivas

1. Substituir credenciais padrão por senhas fortes e únicas.
2. Aplicar o princípio do menor privilégio às contas e aos compartilhamentos.
3. Limitar o SMB às redes e máquinas que realmente necessitam do serviço.
4. Monitorar tentativas de autenticação e configurar alertas para padrões anormais.
5. Aplicar atualizações e desativar versões legadas do protocolo quando possível.
6. Usar controles de limitação de tentativas e bloqueio compatíveis com o ambiente.
7. Proteger evidências e logs para não expor senhas, tokens ou dados pessoais.

## MFA e limitações

MFA reduz o risco em muitos fluxos de autenticação, mas não substitui controles específicos para SMB, especialmente em ambientes legados que não oferecem suporte adequado a MFA. A segurança deve combinar credenciais robustas, controle de rede, permissões mínimas, atualizações e monitoramento.

## Limitações do exercício

O teste foi executado somente contra uma VM intencionalmente vulnerável e com listas pequenas. O resultado depende da configuração específica do laboratório e não comprova a segurança ou vulnerabilidade de outros sistemas.
