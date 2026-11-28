# Arquitetura do Hexatombe: Avatar

## Visão geral

O Hexatombe: Avatar é uma aplicação web de criação de personagens para RPG, desenvolvida com React, TypeScript e Vite.

A aplicação transforma regras de criação de personagens em estruturas de dados, cálculos automatizados e interfaces interativas, permitindo a construção, revisão e exportação de fichas.

O processamento ocorre no navegador, sem necessidade de um servidor dedicado ou cadastro de usuários.

## Tecnologias

| Tecnologia | Responsabilidade |
| --- | --- |
| React | Interface e gerenciamento de estado |
| TypeScript | Tipagem, modelagem de dados e lógica |
| Vite | Desenvolvimento e compilação |
| CSS | Temas elementais e responsividade |
| jsPDF | Geração dinâmica de documentos PDF |
| JSON | Importação e exportação de fichas |
| localStorage | Persistência local de rascunhos |
| Vercel | Publicação da aplicação |

## Arquitetura geral

```mermaid
flowchart TD
    V[Vercel] --> N[Navegador do usuário]
    N --> UI[Interface React]
    UI --> E[Editor de personagens]
    E --> R[Motor de regras e validações]
    R --> F[Estado da ficha]
    F --> P[Prévia do personagem]
    F --> L[(Armazenamento local)]
    F --> J[Exportação JSON]
    J --> I[Importação e validação]
    I --> E
    F --> PDF[Geração de PDF]
```

## Organização do código

| Arquivo | Responsabilidade |
| --- | --- |
| `src/App.tsx` | Estado da aplicação, identidade, atributos, recursos e fluxo de criação |
| `src/impeto/habilidades.ts` | Modelagem, cálculos e validações de habilidades |
| `src/impeto/HabilidadesEditor.tsx` | Interfaces de construção de combate e exploração |
| `src/pdf/exportarFichaPdf.ts` | Geração dos documentos PDF |
| `src/SimboloElemento.tsx` | Representação dos símbolos elementais |
| `src/*.css` | Estilização, identidade visual e responsividade |
| `public/` | Recursos gráficos e arquivos estáticos |

## Motor de regras

As regras de construção de habilidades são organizadas em funções TypeScript que calculam custos, verificam limites e representam diferentes tipos de efeitos.

O editor utiliza essas funções para apresentar os valores calculados durante a criação do personagem.

A separação dessa lógica permite reutilizar os cálculos na interface e na geração dos documentos PDF.

## Gerenciamento de estado

A aplicação utiliza recursos do React, incluindo useState, useEffect e useRef.

O estado representa os dados do personagem, suas escolhas, atributos, recursos, perícias e habilidades.

Esses dados são utilizados pelas diferentes etapas do editor e pelos mecanismos de persistência e exportação.

## Persistência e portabilidade

O rascunho da ficha é armazenado localmente no navegador.

A exportação em JSON permite preservar os dados editáveis do personagem e transferi-los entre dispositivos.

A importação contempla validações estruturais e mecanismos de compatibilidade com formatos anteriores.

## Geração de documentos

A biblioteca jsPDF é utilizada para gerar fichas personalizadas em formato A4.

O documento reúne dados narrativos, atributos, perícias, recursos e habilidades, utilizando uma identidade visual correspondente ao elemento escolhido.

A paginação dinâmica permite acomodar descrições extensas.

## Decisões arquiteturais

- Executar o processamento no navegador.
- Evitar a dependência de servidores dedicados.
- Permitir a utilização sem cadastro.
- Separar os cálculos de habilidades dos componentes de edição.
- Preservar a portabilidade dos personagens por meio de JSON.
- Gerar documentos personalizados para consulta e impressão.

## Relação com o Portal do Mestre

O Hexatombe: Avatar foi o projeto que inspirou a criação do Portal do Mestre.

Atualmente, ambos são aplicações independentes.

O Hexatombe permanece direcionado à criação de personagens para sua campanha específica.

## Limitações

As regras utilizadas pertencem a uma configuração experimental de playtest.

O armazenamento local não oferece sincronização automática entre dispositivos.

A aplicação depende da exportação de arquivos JSON para backups independentes.

## Referências

- [README principal](../README.md)
- [Motor de habilidades](../src/impeto/habilidades.ts)
- [Editor de habilidades](../src/impeto/HabilidadesEditor.tsx)
- [Exportação PDF](../src/pdf/exportarFichaPdf.ts)
