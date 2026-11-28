# Hexatombe: Avatar

**Criador de fichas de RPG com motor de regras, validação de dados e geração dinâmica de PDF.**

Aplicação web desenvolvida com React, TypeScript e Vite para a campanha Hexatombe: Avatar. A ferramenta transforma regras de criação de personagens em cálculos automatizados, orçamentos de recursos e uma interface temática inspirada nos elementos.

**Status:** beta pública · Regras em playtest · Licença MIT para o código próprio

[**Acessar a aplicação**](https://hexatombe-avatar.vercel.app/) · [Documentação técnica](#documentação-técnica) · [Executar localmente](#como-executar-localmente)

## Sobre o projeto

O Hexatombe: Avatar surgiu da necessidade de facilitar a criação e organização de fichas para uma campanha de RPG. O editor evoluiu de uma ferramenta de preenchimento para uma aplicação com modelagem de regras, cálculo de custos, validações, persistência local e exportação de documentos.

A experiência adquirida neste projeto inspirou a criação do [Portal do Mestre](https://github.com/Rickmachado05/portal-do-mestre), uma plataforma independente de gerenciamento de campanhas e mesas virtuais. Atualmente, os dois aplicativos não possuem integração.

## Funcionalidades

| Recurso | Descrição |
| --- | --- |
| Personalização | Nome, retrato, história e cinco identidades elementais: Água, Terra, Fogo, Ar e Não Dobrador |
| Motor de regras | Distribuição de atributos, perícias, recursos, talentos e vantagens com cálculos e validações |
| Construtor de habilidades | Cinco técnicas ativas, uma passiva e até três técnicas de exploração, com orçamentos independentes de combate e exploração |
| Prévia | Revisão da ficha antes de exportar |
| Persistência local | Salvamento automático e recuperação do rascunho no navegador |
| Importação e exportação JSON | Fichas editáveis e portáveis entre dispositivos, com validação e compatibilidade com estruturas anteriores |
| Exportação PDF | Documento A4 temático, com paginação dinâmica e cores associadas ao elemento |
| Responsividade | Editor adaptado para computadores e dispositivos móveis, com navegação por etapas e suporte a telas touch |

## Demonstração da aplicação

![Página inicial do Hexatombe Avatar](docs/screenshots/landing.png)

### Construção do personagem

| Identidade | Arquétipo |
| :---: | :---: |
| ![Identidade](docs/screenshots/identidade.png) | ![Arquétipo](docs/screenshots/arquetipo.png) |
| Personalização narrativa e elemental | Escolha de talentos e vantagens |

| Atributos e recursos | Perícias |
| :---: | :---: |
| ![Atributos](docs/screenshots/atributos.png) | ![Perícias](docs/screenshots/pericias.png) |
| Distribuição de pontos e recursos de combate | Treinamento e especialização |

| Habilidades de combate | Exploração |
| :---: | :---: |
| ![Habilidades](docs/screenshots/habilidades-combate.png) | ![Exploração](docs/screenshots/exploracao.png) |
| Construção de técnicas e cálculo de custos | Orçamento independente de exploração |

| Prévia do personagem | Exportação em PDF |
| :---: | :---: |
| ![Prévia](docs/screenshots/previa.png) | ![PDF exportado](docs/screenshots/pdf-export.png) |
| Revisão dos dados da ficha | Documento personalizado com paginação dinâmica |

## Arquitetura

O processamento ocorre no navegador, sem servidor dedicado, cadastro ou banco de dados remoto. A aplicação combina componentes de interface, estruturas tipadas, regras de negócio, persistência local e geração programática de documentos.

```mermaid
flowchart TD
    U["Usuário"] --> UI["Editor React"]
    UI <--> E["Estado e dados da ficha"]
    E <--> R["Cálculos e validações de regras"]
    E <--> L["Rascunho local"]
    J["Importação JSON"] --> V["Validação e compatibilidade"]
    V --> E
    E --> P["Prévia"]
    E --> X["Exportação JSON"]
    E --> D["Geração de PDF com jsPDF"]
```

O diagrama representa o fluxo lógico da aplicação. Consulte a [arquitetura detalhada](docs/arquitetura.md) e o [motor de regras](docs/motor-de-regras.md) para conhecer a organização dos módulos e as validações.

## Tecnologias

| Tecnologia | Responsabilidade |
| --- | --- |
| React | Interface, componentes e gerenciamento de estado |
| TypeScript | Tipagem, modelagem de dados e regras da ficha |
| Vite | Desenvolvimento e compilação |
| CSS | Temas elementais, identidade visual e responsividade |
| jsPDF | Geração programática de documentos PDF |
| localStorage | Persistência do rascunho no navegador |
| Oxlint | Análise estática do código |
| Vercel | Publicação da aplicação web |

## Processo de desenvolvimento

Desenvolvi este projeto utilizando o ChatGPT como ferramenta de assistência à programação (*AI-assisted development*).

Minha atuação envolveu a definição de requisitos e regras, a modelagem dos recursos e habilidades, a análise da lógica do código, a avaliação de segurança e funcionalidade, os testes no navegador e a revisão das alterações. A IA auxiliou na implementação, depuração, revisão e documentação; as decisões e a aprovação das mudanças permaneceram sob minha responsabilidade.

O desenvolvimento foi incremental, acompanhando as necessidades da campanha. Entre os principais desafios técnicos estão:

- Transformar regras de RPG em estruturas de dados, algoritmos e validações.
- Calcular orçamentos independentes de atributos, recursos, perícias e habilidades.
- Garantir a portabilidade das fichas e a leitura de formatos anteriores.
- Gerar documentos com conteúdo variável, mantendo legibilidade e identidade visual.
- Adaptar a interface a diferentes dimensões de tela.

Veja o [processo de desenvolvimento completo](docs/processo-de-desenvolvimento.md).

## Como criar um personagem

1. Escolha o elemento e preencha a aba **Identidade**, com nome, história e retrato opcional.
2. Em **Arquétipo**, selecione um dos quatro arquétipos, um talento T02 e uma vantagem universal V01.
3. Em **Atributos**, distribua PA e PR e, quando aplicável, escolha uma derivação D01.
4. Em **Perícias**, distribua os pontos de treinamento.
5. Em **Habilidades**, construa cinco técnicas ativas e uma passiva.
6. Em **Exploração**, configure até três técnicas adicionais.
7. Em **Prévia**, revise a ficha e exporte o JSON editável ou o PDF para consulta e impressão.

Para recuperar uma ficha, use **Importar ficha JSON** na página inicial ou **Importar JSON** no editor. A substituição do rascunho atual exige confirmação.

## Regras da campanha

A configuração utiliza uma migração incremental das regras do Ímpeto 1.0 para a escala piloto Avatar A01 (novembro de 2026). Os valores são específicos desta campanha e ainda não estão homologados em playtest; não representam um padrão universal de equilíbrio.

### Escala Avatar A01

| Parâmetro | Valor inicial ou orçamento |
| --- | --- |
| Atributos | 8 atributos, base 8 e teto 14 |
| PA — Pontos de Atributos | 32 |
| PR — Pontos de Recursos | 20 |
| PT — Pontos de Treinamento | 6 |
| HP | 130 |
| Energia (EN) | 120 |
| CA Base | 8 |
| Ataque Base | 2d6 + 2 |
| Regeneração | 0 |
| PC — Pontos de Combate | 100, compartilhados entre ativas e passiva |
| PX — Pontos de Exploração | 35, independentes de PC |

- **Arquétipos T02:** Ofensivo, Defensor, Controlador e Suporte, cada um com três talentos disponíveis. A escolha do talento e de uma das oito vantagens universais V01 é separada das habilidades. A vantagem não consome PC/PX nem ocupa espaço de habilidade.
- **Recursos:** investimentos em HP (+3 por PR), Energia (+5 por PR), CA, Ataque e regeneração (custos progressivos). O nome e a descrição do Ataque Básico são editáveis; não há seleção de perfil fixo de combate.
- **Derivação D01:** opcional quando um atributo chega a 12. Permite Resistência (+3 HP), Reserva (+5 EN) ou Potência (+1 dano fixo no Ataque Básico), com atributo justificativo e anotação narrativa. Não consome PR nem concede CA ou bônus de acerto.
- **Perícias:** 16 perícias agrupadas em Físicas, Exploração, Conhecimento e Sociais. Não treinado (+0), Treinado (+2 por 1 PT) e Especialista (+4 por 2 PT totais).
- **Habilidades H06:** cinco técnicas ativas com cálculo de PC para dano, cura, escudo, mitigação, controle e bônus de CA, considerando alvos, ativação, duração, alcance, limites e custo de EN.
- **Passiva H04.1:** habilidade automática com gatilho, benefício, frequência limitada e custo de PC.
- **Exploração H06:** até três técnicas com PX próprios, classes de potência, escopo, duração, repetição e custo de EN. O teto individual permanece experimental.

Exemplos de investimentos de PR: equilibrado (136 HP, 130 EN, CA 10; 15 PR), defensor (145 HP, 120 EN, CA 11; 19 PR) e suporte (130 HP, 180 EN, CA 10; 18 PR). São exemplos, não classes obrigatórias.

## Persistência, exportação e compatibilidade

### Rascunho e JSON

O rascunho é salvo automaticamente no armazenamento local do navegador, incluindo retrato, técnicas e passiva. Não há backup automático em nuvem: limpar os dados do navegador pode apagar a ficha. Exporte JSON para manter uma cópia editável independente.

O formato exportado utiliza `formato: "hexatombe-avatar-ficha"`, `versaoFormato: 1` e o objeto `ficha`. O editor valida a estrutura antes de substituir o rascunho e também aceita o objeto de rascunho v1 sem invólucro. O limite de importação é 8 MB.

Para preservar a compatibilidade, os campos novos `escalaAvatar`, `atributosImpeto`, `derivacaoD01`, `recursosImpeto`, `arquetipoImpeto`, `talentoArquetipo`, `vantagemUniversal`, `periciasImpeto`, `perfilHabilidades`, `ativasImpeto`, `passivaImpeto` e `exploracaoImpeto` são opcionais na leitura de JSONs anteriores.

- A propriedade antiga `classe` (Lutador, Linha de Frente ou Conjurador) é aceita na leitura, ignorada pelo editor e não é mais exportada.
- O perfil legado `introducao` é convertido para a configuração atual `avatar`.
- A aba antiga `combate` é convertida para `atributos`.
- A ausência de D01 é aceita como nenhuma derivação; quando presente, exige atributo de sustentação com valor 12 ou superior.
- Importar fichas anteriores à A01 recalcula HP e EN com as bases atuais. O editor avisa antes de substituir o rascunho.

### PDF

O PDF é destinado à consulta e impressão, não à reimportação como ficha editável. Utiliza a construção atual A01 e reúne quatro seções principais:

1. Resumo dos recursos e combate.
2. Atributos, perícias, talentos, vantagem e derivação.
3. Cinco técnicas ativas e passiva.
4. Técnicas de exploração e história.

A paginação dinâmica acomoda descrições longas em páginas adicionais, preservando os textos integrais; apenas resumos de consulta rápida podem ser abreviados. O documento mantém o estilo de pergaminho A4, as molduras rituais douradas, as manchas de sangue e as cores do elemento.

Mais detalhes em [Persistência de dados e exportação](docs/persistencia-e-exportacao.md).

## Como executar localmente

Pré-requisitos: Node.js compatível com as dependências do projeto e npm.

```bash
git clone https://github.com/Rickmachado05/hexatombe-avatar.git
cd hexatombe-avatar
npm install
npm run dev
```

Abra o endereço local apresentado pelo Vite.

| Comando | Finalidade |
| --- | --- |
| `npm run dev` | Iniciar o ambiente de desenvolvimento |
| `npm run lint` | Executar análise estática com Oxlint |
| `npm run build` | Verificar TypeScript e gerar a versão de produção |
| `npm run preview` | Visualizar localmente a versão compilada |

## Organização do código

| Caminho | Responsabilidade |
| --- | --- |
| `src/App.tsx` | Interface, estado e regras do editor de personagens |
| `src/impeto/habilidades.ts` | Cálculos e validações de PC, PX e EN (H06/H04.1) |
| `src/impeto/HabilidadesEditor.tsx` | Editor de técnicas de combate e exploração |
| `src/pdf/exportarFichaPdf.ts` | Geração do PDF A4 e paginação dinâmica |
| `src/*.css` | Estilos e temas visuais |
| `src/HexatombeMobile.css` | Adaptações mobile, carregadas após os estilos principais |
| `public/` | Imagens e recursos estáticos |
| `docs/` | Documentação técnica e capturas da aplicação |

## Testes e próximos passos

A estratégia de qualidade combina análise estática, compilação e verificações funcionais no navegador. O equilíbrio das regras precisa ser avaliado separadamente em sessões reais.

- [x] Salvamento local automático e recuperação do rascunho.
- [x] Implementação de importação e exportação JSON.
- [x] Adaptação da interface para dispositivos móveis.
- [x] Publicação da demonstração na Vercel.
- [ ] Ampliar a homologação manual de JSON e fichas legadas.
- [ ] Ampliar os testes de compatibilidade, paginação e impressão do PDF.
- [ ] Homologar as regras experimentais da campanha.
- [ ] Implementar testes unitários do motor de regras e testes automatizados de importação/exportação.
- [ ] Avaliar integração contínua com GitHub Actions.

O projeto ainda não possui uma suíte dedicada de testes automatizados no `package.json`. Consulte [Testes e homologação](docs/testes-e-homologacao.md) para conhecer os cenários e as limitações documentados.

## Documentação técnica

| Documento | Conteúdo |
| --- | --- |
| [Arquitetura do sistema](docs/arquitetura.md) | Estrutura, módulos e fluxo de dados |
| [Motor de regras e validações](docs/motor-de-regras.md) | Modelagem, cálculos e orçamentos |
| [Persistência de dados e exportação](docs/persistencia-e-exportacao.md) | Armazenamento local, JSON e PDF |
| [Processo de desenvolvimento](docs/processo-de-desenvolvimento.md) | Metodologia, autoria, desafios e uso de IA |
| [Testes e homologação](docs/testes-e-homologacao.md) | Estratégia de qualidade, limitações e melhorias |

## Licença e direitos autorais

O código próprio deste projeto é disponibilizado sob a [licença MIT](LICENSE).

Hexatombe: Avatar é um projeto de fãs independente e não oficial, desenvolvido para fins recreativos, educacionais e de portfólio. Não possui afiliação, patrocínio ou endosso dos responsáveis pelas obras que o inspiraram. Marcas, personagens, imagens e demais materiais de terceiros permanecem sujeitos aos direitos e licenças de seus respectivos titulares; a licença MIT não concede direitos sobre essas propriedades intelectuais.

## Autor

**Henrique Machado Souza**

Desenvolvedor Full Stack com ênfase em Back-end.

[GitHub](https://github.com/Rickmachado05) · [LinkedIn](https://www.linkedin.com/in/henrique-machado-782146297/) · Portfólio profissional (em breve)
