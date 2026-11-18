# Política de segurança

Os sistemas da Faculdade ESUP são mantidos pela equipe de TI.

## Como reportar uma vulnerabilidade

Não abra issue pública. Envie um e-mail para **arthur.paz@esup.edu.br** com:

- o sistema ou repositório afetado;
- os passos para reproduzir;
- o impacto que você identificou.

Respondemos em até 3 dias úteis.

## Regras para quem desenvolve

- Nunca coloque senhas, tokens ou chaves no código. Segredos ficam no cofre (OpenBao).
- Se um segredo vazar em um commit, avise a TI na hora para que ele seja trocado. Apagar o commit não basta.
- Alterações na `main` entram por pull request.
