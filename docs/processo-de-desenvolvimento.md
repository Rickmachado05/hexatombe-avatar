# Processo de desenvolvimento

## Origem do projeto

O Hexatombe: Avatar surgiu da necessidade de desenvolver uma ferramenta personalizada de criação de personagens para uma campanha de RPG.

Inicialmente, a proposta era facilitar o preenchimento das fichas e organizar as informações necessárias para as sessões.

Com a evolução do projeto, foram incorporados mecanismos de cálculo, validação de regras, personalização de habilidades, persistência local e geração de documentos.

A experiência adquirida durante esse desenvolvimento também inspirou a criação do Portal do Mestre, atualmente uma plataforma independente.

## Desenvolvimento assistido por inteligência artificial

O projeto foi desenvolvido utilizando o ChatGPT como ferramenta de assistência à programação (AI-assisted development).

Minha participação como desenvolvedor envolveu:

- Definição dos requisitos da aplicação.
- Elaboração e revisão das regras de RPG.
- Planejamento da experiência de utilização.
- Modelagem dos recursos e habilidades.
- Análise da lógica implementada.
- Avaliação de segurança e funcionalidade.
- Testes manuais e identificação de problemas.
- Refinamento da interface e dos documentos exportados.

A inteligência artificial auxiliou na implementação, revisão, depuração e documentação do código.

As decisões sobre as funcionalidades, regras e aprovação das alterações permaneceram sob minha responsabilidade.

## Metodologia

O desenvolvimento ocorreu de maneira incremental, acompanhando as necessidades da campanha e a evolução das regras.

```mermaid
flowchart TD
    A[Necessidade da campanha] --> B[Definição das regras]
    B --> C[Modelagem computacional]
    C --> D[Implementação assistida por IA]
    D --> E[Revisão técnica]
    E --> F[Testes funcionais]
    F --> G{Resultado satisfatório?}
    G -->|Não| H[Refinamento]
    H --> C
    G -->|Sim| I[Aprovação]
    I --> J[Evolução do projeto]
```

## Principais desafios técnicos

### Transformação de regras em algoritmos

As regras de criação de personagens precisaram ser representadas por estruturas de dados, cálculos e mecanismos de validação.

O desenvolvimento envolveu a definição de orçamentos independentes e a construção de habilidades personalizadas dentro dos limites da campanha.

### Portabilidade das fichas

A necessidade de editar personagens em diferentes dispositivos motivou a implementação da importação e exportação em JSON.

Também foram incorporados mecanismos de compatibilidade com estruturas anteriores.

### Geração dinâmica de documentos

A exportação em PDF exigiu a organização de informações de tamanho variável em um documento visualmente consistente.

Foram desenvolvidos mecanismos de paginação para acomodar descrições extensas e diferentes configurações de personagens.

### Evolução das regras

O criador acompanhou a evolução do sistema Ímpeto RPG, incorporando novas estruturas de atributos, perícias, arquétipos e habilidades.

A configuração utilizada no Hexatombe permanece específica da campanha.

## Aprendizados

O desenvolvimento proporcionou experiência prática em:

- Modelagem de regras de negócio.
- Programação com TypeScript.
- Gerenciamento de estado.
- Validação e serialização de dados.
- Geração programática de documentos.
- Desenvolvimento incremental.
- Programação assistida por inteligência artificial.

## Continuidade

O Hexatombe: Avatar representa uma etapa importante da minha trajetória como desenvolvedor.

Embora tenha inspirado o Portal do Mestre, continua sendo uma aplicação independente, dedicada à sua campanha original.

## Autor

Henrique Machado Souza

Desenvolvedor Full Stack com ênfase em Back-end.
