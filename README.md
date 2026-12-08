# Finanças na Mão por LCC.hub

Plugin do **Finanças na Mão**, programa do Sebrae RN que ajuda o micro e pequeno
empreendedor a organizar o caixa e a buscar crédito com consciência.
Desenvolvido, publicado e operado pela LCC.hub (A L P de Vasconcelos Ltda),
parceira tecnológica do Sebrae RN, com autorização do Sebrae RN para usar a
marca Finanças na Mão. O Sebrae RN é o controlador dos dados; a LCC.hub, a
operadora.

Com o plugin, quem já usa o Finanças na Mão conversa com o Claude sobre os
próprios dados, em português:

- **Caixa:** entradas, saídas, Pix e o resumo do mês, das contas conectadas via
  Open Finance.
- **Recebíveis de cartão:** valor livre, agenda e evolução mês a mês.
- **Crédito:** andamento dos pedidos e comparação das propostas já recebidas dos
  bancos.
- **Crédito consciente:** perguntas para refletir antes de pegar um empréstimo.

## Só consulta

O plugin não contrata crédito, não antecipa recebíveis, não faz pagamentos nem
transferências e não pede senha de banco. Essas ações continuam no site do
Finanças na Mão.

## Não é aconselhamento profissional

As respostas são informativas e educativas. Não são aconselhamento financeiro,
jurídico ou de crédito profissional, nem recomendação de contratar qualquer
produto. Antes de decidir, consulte o banco, um consultor do Sebrae ou um
profissional de sua confiança.

## Dados

As respostas do conector trazem só o necessário para a pergunta: sem CPF, sem
número completo de conta (só o banco e os 4 últimos dígitos) e sem dados de
contato de terceiros, como os do cônjuge. Detalhes na seção 15 da política de
privacidade.

## Como funciona

- **Skill** `financas-na-mao`: orienta o assistente (tom, limites e crédito
  consciente).
- **Conector MCP** `https://mcp.sebrae.lcchub.com.br/mcp`: lê os dados da pessoa
  depois do login OAuth com a conta do Finanças na Mão. A conexão só enxerga os
  dados da própria pessoa.

## Links

- Programa: https://financasnamao.rn.sebrae.com.br
- Publisher e conectores: https://lcchub.com.br/conectores
- Política de privacidade: https://sebrae.lcchub.com.br/legal/financas-na-mao/politica-de-privacidade.html
- Termos de uso: https://sebrae.lcchub.com.br/legal/financas-na-mao/termos-e-condicoes-de-uso.html
- Suporte: https://lcchub.com.br/conectores#suporte (contato@lcchub.com.br)

## Licença

Todos os direitos reservados. Veja [LICENSE](LICENSE).
