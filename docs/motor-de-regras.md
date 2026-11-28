# Motor de regras e validações

## Objetivo

O Hexatombe: Avatar transforma regras de RPG em lógica computacional, permitindo construir personagens dentro de limites definidos pela campanha.

A implementação contempla estruturas de dados tipadas, cálculos automáticos, validações de entradas e controle de orçamentos independentes.

## Modelagem de dados

O TypeScript é utilizado para representar diferentes estruturas do sistema:

- Atributos.
- Recursos de combate.
- Arquétipos e talentos.
- Perícias.
- Habilidades ativas.
- Habilidades passivas.
- Técnicas de exploração.

As habilidades possuem tipos específicos para representar seus efeitos, dados, alvos, duração, alcance e formas de ativação.

## Orçamentos de construção

A escala experimental Avatar A01 utiliza cinco orçamentos independentes.

| Recurso | Finalidade | Pontos disponíveis |
| --- | --- | --- |
| PA | Pontos de atributos | 32 |
| PR | Pontos de recursos | 20 |
| PT | Pontos de treinamento | 6 |
| PC | Pontos de combate | 100 |
| PX | Pontos de exploração | 35 |

Esses valores pertencem à configuração experimental da campanha Hexatombe: Avatar e não representam uma configuração universal obrigatória do Ímpeto RPG.

## Cálculo de habilidades

O módulo habilidades.ts concentra funções responsáveis pelo cálculo dos custos de construção e utilização das técnicas.

| Função | Responsabilidade |
| --- | --- |
| custoPC | Calcular o custo de uma habilidade ativa |
| custoPassiva | Calcular o custo de uma habilidade passiva |
| custoPX | Calcular o custo de exploração |
| custoEN | Determinar o consumo de energia em combate |
| custoENPX | Determinar o consumo de energia em exploração |
| ativacaoValida | Verificar a compatibilidade entre efeito e ativação |
| validaConstrucao | Validar a estrutura e os orçamentos das habilidades |

## Exemplo de cálculo

Uma habilidade de dano possui um custo inicial baseado na quantidade e no tipo dos dados utilizados, além do bônus fixo.

O custo pode ser modificado conforme:

- Quantidade de alvos.
- Forma de ativação.
- Alcance ampliado.
- Efeitos adicionais.
- Duração, quando permitida.

Por exemplo, uma habilidade de dano de 2d6+2, com ação principal, um alvo e sem modificadores adicionais, possui o seguinte custo:

- Dois dados d6: 8 PC.
- Bônus fixo de +2: 4 PC.
- Custo total: 12 PC.
- Consumo de energia: 6 EN.

Os cálculos seguem os valores experimentais implementados no sistema.

## Limites de construção

A configuração atual da campanha estabelece:

| Categoria | Limite |
| --- | --- |
| Habilidades ativas | 5 |
| Habilidades passivas | 1 |
| Técnicas de exploração | Até 3 |
| Custo individual de ativa | 28 PC |
| Custo da passiva | 20 PC |
| Custo individual de exploração | 16 PX |
| Orçamento compartilhado de combate | 100 PC |
| Orçamento de exploração | 35 PX |

Os orçamentos de combate e exploração não podem ser convertidos entre si.

## Fluxo de validação

```mermaid
flowchart TD
    A[Usuário modifica a ficha] --> B[Calcular custos]
    B --> C[Validar estrutura e regras]
    C --> D{Construção válida?}
    D -->|Não| E[Rejeitar alteração]
    D -->|Sim| F[Atualizar estado da ficha]
    F --> G[Atualizar interface]
    F --> H[Salvar rascunho local]
    F --> I[Disponibilizar dados para exportação]
```

## Validação de dados

O motor utiliza verificações em tempo de execução para identificar dados incompatíveis com as estruturas esperadas.

Entre as validações implementadas estão:

- Tipos de dados.
- Valores mínimos e máximos.
- Quantidade de habilidades.
- Compatibilidade entre efeitos e ativações.
- Limites individuais de construção.
- Limites dos orçamentos compartilhados.

Essas verificações também auxiliam na validação de fichas importadas em JSON.

## Reutilização da lógica

As funções de cálculo são utilizadas pelo editor de habilidades e pelo módulo de geração de PDF.

Essa abordagem reduz a duplicação de regras e favorece a consistência entre os valores apresentados na interface e os valores exportados.

Parte da lógica de atributos, perícias, recursos e compatibilidade de fichas permanece centralizada no App.tsx.

## Limitações e evolução

O motor utiliza regras experimentais de playtest, sujeitas a alterações de balanceamento.

A validação computacional verifica a conformidade com as regras implementadas, mas não substitui a avaliação narrativa do mestre nem os testes de equilíbrio em sessões reais.

## Referências

- [Motor de habilidades](../src/impeto/habilidades.ts)
- [Editor de habilidades](../src/impeto/HabilidadesEditor.tsx)
- [Lógica da aplicação](../src/App.tsx)
- [Arquitetura geral](arquitetura.md)
