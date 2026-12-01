# Despensa Alerta

Aplicativo Android nativo para controlar a validade de alimentos, produtos de limpeza e itens de higiene da casa, ajudando a reduzir o desperdício de produtos esquecidos em armários, geladeiras e freezers.

| | |
|---|---|
| **Disciplina** | AS65D – Programação para Dispositivos Móveis – Turma N15 (UTFPR) |
| **Aluno** | Douglas Nascimento de Matos |
| **Tema** | Gestão de validade de suprimentos domésticos e controle de desperdício |
| **Plataforma** | Android nativo, Java, Android Studio |

**Vídeo de apresentação:** https://drive.google.com/file/d/1YciP3JJTLImQP9GiPEmiKiHxm2pZzLXv/view?usp=drivesdk

---

## 1. Objetivo

Oferecer um lugar único para acompanhar as datas de vencimento dos produtos da casa, mostrando o que já venceu, o que vence nos próximos 7 dias e o que ainda está dentro da validade. O app também registra o destino de cada item (consumido ou descartado), o que permite ver quanto foi aproveitado e quanto foi desperdiçado.

## 2. Funcionalidades

### 2.1 Cadastro e gerenciamento de itens (CRUD)
- **Cadastrar** um item com nome, categoria, quantidade, local de armazenamento e data de validade.
- **Listar** os itens disponíveis, ordenados do vencimento mais próximo ao mais distante.
- **Editar** qualquer informação de um item.
- **Excluir** um item, com confirmação antes de apagar.

### 2.2 Painel de monitoramento
- Cabeçalho com o total de itens disponíveis.
- Três cards com a quantidade de itens **Vencidos**, **Vencendo nos próximos 7 dias** e **Na validade**. Tocar em um card abre a lista de itens já filtrada por aquele status.
- Card **Últimos 30 dias**, com a porcentagem de itens aproveitados (consumidos em relação ao total de baixas) e uma barra de progresso.
- Lista **Precisam de atenção**, com os itens vencidos e os que vencem em até 7 dias.

### 2.3 Consulta e filtragem
- Busca por nome.
- Filtro por **status de validade**: Todos, Vencidos, Próximos 7 dias, Na validade.
- Filtro por **categoria**: Laticínios, Carnes, Grãos, Padaria, Frutas e verduras, Bebidas, Enlatados, Limpeza, Higiene, Outros.
- Filtro por **local de armazenamento**: Armário, Geladeira, Freezer, Área de serviço, Banheiro, Outro.

### 2.4 Registro de baixa e histórico
- Marcar um item como **Consumido** ou **Descartado**. Ele sai da lista de disponíveis e vai para o histórico com a data da baixa.
- Histórico com filtro **Todos / Consumidos / Descartados**.
- **Restaurar** um item do histórico, para desfazer uma baixa feita por engano.

## 3. Telas e fluxo de uso

| Tela | Descrição |
|---|---|
| **Painel** | Resumo da despensa: totais por status, aproveitamento e itens que precisam de atenção |
| **Itens** | Lista completa com busca e filtros por status, categoria e local |
| **Histórico** | Itens consumidos e descartados, com filtro por situação |
| **Detalhes do item** | Informações do item e as ações Editar, Consumido, Descartado, Excluir ou Restaurar |
| **Formulário** | Cadastro e edição de itens, com validações |

```
MainActivity (barra de navegação inferior)
├── Painel ──── toque em um card de status ──> Itens (já filtrado)
├── Itens ──────┐
├── Histórico ──┴── toque em um item ──> Detalhes do item ── Editar ──> Formulário
└── botão "Novo item" ─────────────────────────────────────────────────> Formulário
```

## 4. Arquitetura

O projeto é organizado em camadas, separadas por pacote:

```
app/src/main/java/br/edu/utfpr/despensaalerta/
├── MainActivity.java              Navegação entre Painel, Itens e Histórico
├── model/
│   ├── Item.java                  Entidade do banco (tabela "itens")
│   ├── StatusValidade.java        Vencido / Vencendo / Na validade e as faixas de datas
│   └── SituacaoItem.java          Ativo / Consumido / Descartado
├── data/
│   ├── AppDatabase.java           Banco Room e dados de exemplo iniciais
│   ├── ItemDao.java               Consultas SQL
│   ├── Conversores.java           Conversão de LocalDate e SituacaoItem para o banco
│   ├── ItemRepository.java        Acesso ao banco em segundo plano, resultados por callback
│   └── ResumoBaixas.java          Totais de consumidos/descartados e percentual aproveitado
├── ui/
│   ├── painel/PainelFragment.java
│   ├── itens/ItensFragment.java
│   ├── historico/HistoricoFragment.java
│   ├── item/DetalheItemActivity.java
│   ├── item/FormularioItemActivity.java
│   ├── adapter/ItemAdapter.java   Adaptador do RecyclerView usado nas listas
│   └── Selos.java                 Cores dos selos de status
└── util/
    └── DataUtils.java             Formatação de datas e textos de prazo
```

## 5. Tecnologias

- Java 17, Android Studio, Gradle 8.11 e Android Gradle Plugin 8.7
- Android SDK: mínimo API 26 (Android 8.0), alvo API 35 (Android 15)
- AndroidX AppCompat, ConstraintLayout e RecyclerView
- Material Components 1.12 (Material 3)
- Room 2.6.1 (SQLite)
- JUnit 4 nos testes unitários

## 6. Como executar

1. Clone o repositório, ou baixe o `.zip` e descompacte:
   ```
   git clone https://github.com/douglasnascimento-dev/DispositivosMoveis.git
   ```
2. No Android Studio, abra a pasta raiz do projeto (*File → Open*).
3. Aguarde a sincronização do Gradle (*File → Sync Project with Gradle Files*).
4. Crie um emulador com API 26 ou superior (*Tools → Device Manager*) ou conecte um celular com depuração USB ativada.
5. Selecione a configuração **app** e clique em ▶ **Run**.

Testes unitários: clique com o botão direito em `app/src/test` e escolha *Run 'Tests'*, ou rode `./gradlew test` no terminal.

## 7. Testes

Os testes unitários (`app/src/test`) verificam:
- a classificação de status de validade (vencido, vencendo, na validade), incluindo os limites de 0 e 7 dias;
- que as faixas de datas usadas nas consultas SQL batem com o status calculado;
- o cálculo do percentual de aproveitamento.

## 8. Resultados e limitações

**Resultados:**
- Todas as funcionalidades da proposta inicial foram implementadas: CRUD completo, painel por status, busca e filtros, e registro de baixa com histórico.
- Também foram incluídos o indicador de aproveitamento, a restauração de baixas e as validações do formulário.

**Limitações e possíveis melhorias:**
- **Sem lembretes:** o app não envia notificações sobre itens perto de vencer. É preciso abrir o app para ver os alertas.
- **Sem leitura de código de barras:** os produtos são cadastrados manualmente.
- **Sem backup ou sincronização:** os dados ficam só no aparelho e são perdidos se o app for desinstalado.
- **Listas fixas:** categorias e locais vêm de uma lista definida no app e não podem ser personalizados.
- **Uma quantidade por cadastro:** a baixa vale para o item inteiro, sem baixa parcial de unidades.
