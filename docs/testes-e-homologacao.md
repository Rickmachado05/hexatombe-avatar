# Testes e homologação

## Estratégia de qualidade

O desenvolvimento do Hexatombe: Avatar combina verificações estáticas de código e testes funcionais no navegador.

O objetivo é avaliar a consistência das regras implementadas, a integridade dos dados dos personagens e a qualidade dos documentos exportados.

## Verificações de código

| Comando | Finalidade |
| --- | --- |
| `npm run lint` | Análise estática utilizando Oxlint |
| `npm run build` | Verificação TypeScript e compilação com Vite |
| `npm run dev` | Execução local para desenvolvimento e testes |
| `npm run preview` | Visualização local da versão compilada |

## Homologação funcional

A validação manual contempla diferentes etapas da criação de personagens.

### Identidade e personalização

- Seleção dos elementos disponíveis.
- Preenchimento dos dados narrativos.
- Importação de retratos.
- Aplicação dos temas visuais.

### Motor de regras

- Distribuição dos pontos de atributos.
- Investimento nos recursos de combate.
- Distribuição dos pontos de treinamento.
- Cálculo dos custos de habilidades.
- Controle dos orçamentos de combate e exploração.
- Rejeição de configurações incompatíveis.
- Atualização dos valores calculados.

### Persistência e importação

- Recuperação do rascunho após recarregar a página.
- Exportação de fichas em JSON.
- Reimportação dos arquivos exportados.
- Rejeição de arquivos inválidos.
- Compatibilidade com estruturas anteriores.
- Confirmação antes de substituir o personagem atual.

### Exportação em PDF

- Correspondência entre a ficha e o documento gerado.
- Aplicação das cores do elemento.
- Organização das informações.
- Paginação de descrições extensas.
- Preservação da legibilidade.
- Consulta digital e impressão em formato A4.

### Responsividade

- Navegação em computadores.
- Navegação em dispositivos móveis.
- Adaptação dos componentes às diferentes larguras.
- Acessibilidade dos controles de edição.
- Disponibilidade das funções de importação e exportação.

## Ciclo de validação

```mermaid
flowchart TD
    A[Implementação] --> B[Verificação estática]
    B --> C[Testes no navegador]
    C --> D[Validação dos cálculos e documentos]
    D --> E{Resultado satisfatório?}
    E -->|Não| F[Identificar e corrigir problemas]
    F --> B
    E -->|Sim| G[Aprovar alteração]
```

## Validação das regras de RPG

A conformidade computacional com as regras implementadas não garante, isoladamente, o equilíbrio do sistema de RPG.

As regras experimentais da campanha também precisam ser avaliadas em sessões reais, considerando diferentes configurações de personagens e situações narrativas.

## Limitações atuais

- As regras da campanha permanecem em playtest.
- O armazenamento local depende do navegador.
- Não existe sincronização automática em nuvem.
- O PDF não pode ser reimportado como ficha editável.
- A compatibilidade com diferentes dispositivos requer validação contínua.
- O package.json ainda não disponibiliza uma suíte dedicada de testes automatizados.

## Melhorias futuras

- [ ] Implementar testes unitários para o motor de regras.
- [ ] Automatizar testes de cálculo de custos.
- [ ] Criar testes de importação e exportação JSON.
- [ ] Verificar automaticamente a migração de fichas antigas.
- [ ] Ampliar os testes de paginação de documentos PDF.
- [ ] Implementar verificações automatizadas de interface.
- [ ] Avaliar a integração contínua com GitHub Actions.

## Referências

- [Configuração do projeto](../package.json)
- [Motor de regras](../src/impeto/habilidades.ts)
- [Arquitetura geral](arquitetura.md)
- [Persistência e exportação](persistencia-e-exportacao.md)
- [Processo de desenvolvimento](processo-de-desenvolvimento.md)
