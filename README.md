# Agentes-Contabilidade

Pacote de conteúdo adicional (DLC) da **Braia Base** para escritórios de contabilidade: agentes das áreas **contábil, folha (departamento pessoal), secretaria e fiscal**, acompanhados das respectivas **skills**.

```
agents/   18 agentes (.md)
skills/   16 skills (cada uma em skills/<nome>/SKILL.md)
```

## Agentes

| Área | Agente | Origem |
|---|---|---|
| Contábil | `victor` (contábil e controladoria) | Braia-esc-contabilidade-Hermes |
| Contábil | `fechamento-mensal`, `balancete-analise`, `dre-gerencial`, `lancamentos-contabeis-padrao`, `plano-contas-cpc`, `ativo-imobilizado-depreciacao`, `fluxo-caixa-projetado`, `valuation-pme`, `due-diligence-contabil`, `ecd-escrituracao-contabil-digital` | braia-contabil-cli |
| Contábil (conciliações) | `conciliacao-bancaria`, `conciliacao-cartoes-credenciadora`, `conciliacao-clientes`, `conciliacao-fornecedores` | braia-contabil-cli |
| Folha | `agnaldo` (departamento pessoal) | Braia-esc-contabilidade-Hermes |
| Fiscal | `daiane` (fiscal e tributário) | Braia-esc-contabilidade-Hermes |
| Secretaria | `isaura` (secretaria e atendimento) | Braia-esc-contabilidade-Hermes |

## Skills

| Skill | Área |
|---|---|
| `apuracao-simples-nacional`, `analise-tributaria-regime`, `calculo-pis-cofins-nao-cumulativo`, `retencoes-tributarias-tomador`, `reforma-tributaria-cbs-ibs`, `tributacao-infoprodutos` | Fiscal |
| `dimob`, `dirf`, `dmed` | Fiscal (obrigações acessórias) |
| `irpf-aluguel-carne-leao`, `irpf-investimentos-bolsa` | Fiscal (pessoa física) |
| `ecd-escrituracao-contabil-digital`, `conciliacao-bancaria-educacional`, `dre-gerencial`, `due-diligence-contabil` | Contábil |
| `abertura-empresa-cnpj` | Contábil / legalização |

## Lacunas conhecidas

- `agnaldo` (folha) e `isaura` (secretaria) ainda não têm skills próprias.
- Não há skill dedicada a ICMS/ISS/EFD para a `daiane`.

## Licença e uso

Conteúdo de autoria da SUPERBRAIN INTELIGENCIA PERICIAL E CONTABIL LTDA, com créditos mantidos. Algumas skills trazem `LICENSE.md` que **proíbe publicação em repositório público**: este repositório é público apenas por enquanto e deve passar a **privado** antes da distribuição a clientes.
