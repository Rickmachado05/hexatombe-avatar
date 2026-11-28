# Persistência de dados e exportação

## Visão geral

O Hexatombe: Avatar possui três mecanismos complementares para preservar e disponibilizar os dados dos personagens:

- Salvamento automático no navegador.
- Importação e exportação de arquivos JSON.
- Geração dinâmica de documentos PDF.

Todo o processamento ocorre no navegador, sem necessidade de banco de dados remoto ou cadastro de usuários.

## Persistência local

O editor utiliza localStorage para armazenar o rascunho da ficha em desenvolvimento.

Os dados são serializados em JSON e armazenados automaticamente conforme o estado da aplicação é atualizado.

Ao reabrir o aplicativo, o rascunho é recuperado e validado antes de ser utilizado.

### Limitações

- Os dados estão associados ao navegador utilizado.
- Não existe sincronização automática entre dispositivos.
- A limpeza dos dados do navegador pode remover o rascunho.
- O armazenamento local não substitui um backup independente.

## Exportação JSON

A exportação JSON permite preservar a estrutura editável do personagem.

O arquivo contém informações como:

- Identidade e elemento.
- Retrato e história.
- Atributos e perícias.
- Arquétipo, talento e vantagem.
- Recursos de combate.
- Habilidades ativas e passiva.
- Técnicas de exploração.

O formato utiliza um identificador e um número de versão para auxiliar na identificação e compatibilidade dos arquivos.

Exemplo simplificado da estrutura:

```json
{
  "formato": "hexatombe-avatar-ficha",
  "versaoFormato": 1,
  "ficha": {}
}
```

O objeto ficha foi omitido neste exemplo. Um arquivo válido precisa conter os dados exigidos pelo editor.

## Importação e validação

A importação realiza verificações antes de substituir o personagem em edição.

O processo contempla:

- Limite de arquivo de 8 MiB.
- Leitura e interpretação do JSON.
- Identificação do formato.
- Validação estrutural dos dados.
- Verificação das regras e dos orçamentos aplicáveis.
- Confirmação antes de substituir o rascunho atual.

Arquivos incompatíveis ou inválidos são rejeitados.

## Compatibilidade entre versões

O projeto possui mecanismos para recuperar fichas de versões anteriores.

Campos legados podem ser aceitos, ignorados ou convertidos conforme as regras da versão atual.

A migração preserva informações narrativas das habilidades antigas, permitindo que o usuário configure novamente seus efeitos dentro do sistema atualizado.

Essa estratégia reduz a perda de informações durante a evolução do aplicativo, embora valores e regras experimentais possam sofrer alterações.

## Fluxo de persistência

```mermaid
flowchart TD
    A[Editor de personagens] --> B[Estado da ficha]
    B --> C[Serialização JSON]
    C --> D[(localStorage)]
    C --> E[Arquivo JSON]
    D --> F[Leitura e validação]
    E --> F
    F --> G{Dados válidos?}
    G -->|Não| H[Rejeitar dados]
    G -->|Sim| I[Recuperar ou importar ficha]
    I --> A
    B --> J[Gerador PDF]
    J --> K[Documento para consulta]
```

## Geração dinâmica de PDF

A geração de documentos utiliza a biblioteca jsPDF.

O módulo de exportação transforma os dados estruturados do personagem em um documento A4 personalizado.

O PDF contempla quatro seções iniciais:

1. Identidade e recursos de combate.
2. Atributos, perícias e escolhas do personagem.
3. Habilidades ativas e passiva.
4. Técnicas de exploração e história.

## Paginação dinâmica

Descrições extensas exigem tratamento específico para evitar cortes e sobreposições.

A implementação utiliza:

- Divisão de textos conforme a largura disponível.
- Controle da altura dos blocos de conteúdo.
- Verificação dos limites da página.
- Criação automática de páginas adicionais.
- Continuidade visual das seções.
- Abreviação de determinados resumos de consulta rápida.

A identidade visual do documento é mantida conforme o elemento do personagem.

## Reutilização das regras

O gerador de PDF utiliza funções do motor de habilidades para calcular os custos e apresentar os valores das técnicas.

Essa reutilização reduz a duplicação da lógica entre a interface e o documento exportado.

## JSON e PDF: responsabilidades diferentes

| Formato | Finalidade | Reimportação |
| --- | --- | --- |
| JSON | Backup e transferência dos dados editáveis | Sim |
| PDF | Consulta, compartilhamento e impressão | Não |

## Referências técnicas

- [Gerenciamento de estado e persistência](../src/App.tsx)
- [Gerador de documentos PDF](../src/pdf/exportarFichaPdf.ts)
- [Motor de habilidades](../src/impeto/habilidades.ts)
- [Arquitetura geral](arquitetura.md)
- [Motor de regras e validações](motor-de-regras.md)
