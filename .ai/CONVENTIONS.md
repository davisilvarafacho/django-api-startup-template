# Conventions

Documento formal de padrões, convenções e regras de negócio adotadas no desenvolvimento de software django na Zettabyte. Consolida arquitetura e diretrizes obrigatórias de codificação para manutenção da consistência, legibilidade e qualidade do código ao longo do tempo. Devem ser seguidas à risca.

---

## 0. Conceitos básicos do projeto

### 0.1. Estrutura

- `api/` (raiz do projeto) - pacote de configuração do django (`settings`, `urls`, `asgi`, `wsgi`). Não confundir com `apps/api`.
- `apps.api` - diretório agrupador (ver 1.1.1). Não é um app.
- `apps.api.base` - app com o código a ser herdado no projeto inteiro. ex: views, models, serializers, admin, filtersets, etc.
- `apps.api.core` - app com o código relacionado a api em si e não quanto à regra de negócio. ex: checks, errors, etc.

### 0.2. Considerações

- Utiulize o `uv` para comandos.
- Nunca crie migrações na mão, sempre utilize o comando `makemigrations`. Exceção: data migrations (`RunPython`), que partem de `makemigrations --empty` e são escritas manualmente.
- Nunca instale/atualize/remova/modifique nenhuma dependência sem antes pedir o consentimento explicito do dev.
- Nunca utilizar o argumento `db_index` nos fields. Índices explícitos são sempre declarados em `Meta.indexes`. Os índices implícitos criados pelo Django (`ForeignKey`, `unique=True`) são mantidos e não devem ser desativados.
- Sempre utilize data e hora em campos separados, nunca datetime.

### 0.3. Nomenclatura

De todas as entidades de código que temos, os models e os handlers (funções) são os únicos que não têm sufixo.

| Entidade | Sufixo | Exemplo |
|---|---|---|
| Models | - | `Sale` |
| Choices | `Choices` | `SaleStatusChoices` |
| Serializers (leitura) | `ReadSerializer` | `SaleReadSerializer` |
| Serializers (escrita) | `WriteSerializer` | `SaleWriteSerializer` |
| Handlers | - (`<verbo>_<model>`) | `cancel_sale()`, `duplicate_sale()` |
| FilterSets | `FilterSet` | `SaleFilterSet` |
| ViewSets | `ViewSet` | `SaleViewSet` |
| APIViews | `View` | `LoginView` |
| Docs (OpenAPI) | `_docs` | `sale_viewset_docs` |

- Handlers serão, preferencialmente, funções. Regras específicas a definir.
- Arquivos de domínio dos pacotes (`models/`, `serializers/`, `views/`, etc.) seguem a regra de plural: snake_case, todas as palavras no plural. ex: `sales.py`, `sales_items.py`.

### 0.4. Exceções

Estas convenções são o padrão obrigatório. O agente pode aplicar uma exceção sem aprovação prévia quando uma instrução específica da tarefa exigir outra abordagem, quando uma ferramenta ou framework impuser uma restrição, ou quando seguir a convenção causar um problema concreto de correção, segurança, compatibilidade ou desempenho.

A exceção deve se limitar ao necessário. O agente deve explicar no resumo do trabalho qual regra foi desviada e por quê. Não deve abrir exceções apenas por preferência pessoal, conveniência ou velocidade.

O agente deve perguntar ao dev antes de decidir quando a escolha depender de uma regra de negócio, permissão ou contrato externo ainda não definido e não houver uma opção segura e clara. Alterações de dependências continuam sujeitas à regra de consentimento explícito da seção 0.2.

---

## 1. Arquitetura da API

### 1.1. Localização dos Apps

Todos os apps da aplicação **devem** ficar sempre dentro da pasta `apps/`, na raiz do projeto. Não é permitido manter apps soltos fora dessa pasta.

Ao criar um app deve-se utilizar o comando `uv run manage.py start_api_app` - comando personalizado que já adiciona no `INSTALLED_APPS`, cria as pastas, etc.

#### 1.1.1. Agrupadores e Subapps

- **Agrupador:** diretório que apenas agrupa apps e não é um app em si (vazio, sem `models`, `apps.py`, etc.). É uma exceção à regra; hoje existe apenas `apps/api`, que agrupa os apps `base` e `core`. Não criar novos agrupadores.
- **Subapp:** quando um app tiver apps correlacionados quanto à regra de negócio, eles ficam dentro da pasta `subapps`, dentro do próprio app, ex: `apps.sales.subapps.sales_category`. A estrutura é recursiva: todo subapp segue exatamente a mesma estrutura de um app.
- O nome de um subapp **sempre** especifica a quem pertence, prefixado pelo app pai. ex: `sales_items`, nunca `items`. Isso também garante que o label do app (último segmento do caminho) seja único no projeto. `apps.api.base` e `apps.api.core` são isentos dessa regra.
- Decidir se um model dependente (ver 2.6) fica no mesmo app ou vira um subapp é, por enquanto, uma decisão do dev junto ao agente, caso a caso.

### 1.2. Organização Modular

Todos os módulos da aplicação (`models`, `serializers`, `handlers`, `views`, `views/docs`, `filtersets`, `admin`, `tests`) **devem** ser organizados como pacotes Python (pastas), separados por contexto e coesão. Não é permitido manter esses elementos como arquivos únicos por app. `urls` é a exceção: sempre um arquivo único (`urls.py`).

- `handlers` - service layer. Concentram a regra de negócio, que não deve ficar em views, serializers ou models.
- Todo pacote **deve** reexportar seus símbolos públicos via `__init__.py`. Em `models/` isso é obrigatório também para o Django: models não importados no `__init__.py` não são vistos pelo `makemigrations`.

**Estrutura de referência:**

```
/apps
    /sales
        /admin
            domain_a.py
            domain_b.py
        /models
            domain_a.py
            domain_b.py
        /serializers
            domain_a.py
            domain_b.py
        /views
            /docs
                domain_a.py
                domain_b.py
            domain_a.py
            domain_b.py
        /filtersets
            domain_a.py
            domain_b.py
        /tests
            test_domain_a.py
            test_domain_b.py
        /handlers
            domain_a.py
            domain_b.py
        urls.py
        /sales_items          # subapp, mesma estrutura de um app
            /models
            /serializers
            ...
```

---

## 2. Models

### 2.1. Choices

- Sempre utilizar `models.Choices` (subclasses como `TextChoices` / `IntegerChoices`).
- Deve ser declarada no começo do arquivo do model sempre.

### 2.2. Ordem dos Argumentos dos Fields

Os argumentos de cada `Field` **devem** seguir a ordem fixa abaixo, sempre nomeados e declarados de forma formatada (legível). Cada field usa apenas os argumentos que precisar, mantendo a ordem relativa:

1. `verbose_name` (`gettext_lazy`)
2. `to`, `on_delete`
3. `related_name`, `related_query_name`, `limit_choices_to`, `through`, `to_field`
4. `max_length`, `max_digits`, `decimal_places`, `upload_to`, `auto_now`, `auto_now_add`
5. `choices`
6. `validators`
7. `primary_key`, `unique`
8. `blank`, `null`
9. `default`, `db_default`
10. `editable`
11. `help_text`
12. `db_comment`

Sempre preencher `help_text` e `db_comment` com o exato mesmo texto, com uma descrição simples e direta do campo relacionado à lógica de negócios.

#### 2.2.1. `related_name`

- Por padrão, não declarar: o nome reverso vem de `Meta.default_related_name`.
- Declarar apenas quando o model tiver mais de uma FK para o mesmo model, a partir da segunda em diante (a primeira continua usando o `default_related_name`).
- FKs herdadas da `Base` seguem a mesma regra: `last_updated_by` (segunda FK para o usuário, após `created_by`) já declara seu próprio `related_name` na `Base`.

### 2.3. Classe Meta

A classe `Meta` de cada model **não** herda a `Meta` da `Base`: todos os atributos são redeclarados manualmente. Ela **deve** declarar, no mínimo:

- `db_table` - snake_case, sempre no plural; quando for um nome composto, todas as palavras no plural. ex: `ProductCategory` → `products_categories`.
- `ordering = ["-id"]`
- `default_related_name` - mesma regra do `db_table`. ex: `ProductCategory` → `products_categories`.
- `permissions` - seguindo o padrão de código de permissões descrito abaixo. Default `[]` quando não houver necessidade.
- `indexes` - default `[]` quando não houver necessidade.
- `verbose_name` - com `gettext_lazy`.
- `verbose_name_plural` - com `gettext_lazy`.

#### 2.3.1. Padrão de Códigos de Permissão

- Cada funcionalidade tem sua própria permissão.
- As permissões padrão do Django (`view`, `add`, `change`, `delete`) cobrem as actions padrão, são criadas automaticamente e **nunca** devem ser declaradas em `Meta.permissions`.
- Toda action nova (fora das padrão) **deve** vir acompanhada da criação de uma permissão customizada própria. Se já existir uma permissão para aquela action, ela **não** deve ser alterada.
- Em `Meta.permissions` entram apenas permissões customizadas, no formato `can_<ação>_<model>`:
  - `<ação>`: verbo **em inglês**, snake_case, igual ao nome da action. ex: `cancel`, `duplicate`, `finish`.
  - `<model>`: nome do model **em minúsculas, sem separadores, da mesma forma que o django "enxerga" o nome dos modelos internamente** (`model_name`).
  - ex: `Sale` → `can_cancel_sale`; `SaleItem` → `can_cancel_saleitem`.
- A descrição da permissão é em pt-br.

```python
permissions = [
    ["can_cancel_sale", "Pode cancelar venda"],
    ["can_finish_sale", "Pode finalizar venda"],
]
```

### 2.4. Herança

- Todo model **deve** herdar da classe base de models do projeto (`Base`).
- A herança garante:
  - Manager de "ativos".
  - Managers de contexto (multitenant, etc.).
- O manager padrão (`objects`) **não** aplica filtros e é sempre o primeiro declarado, pois o DRF valida unicidade e FKs por ele. Managers filtrados têm nomes próprios (ex.: `actives`).

Tudo o que deve ser herdado, deve ficar no app `apps.api.base`. Ele é o alicerce do nosso código.

### 2.5. Métodos Obrigatórios

- Todo model **deve** implementar o método `__str__`. Peça ao dev para informar/confirmar quais campos serão incluídos na implementação.

### 2.6. Submodelos

- Será muito comum termos modelos estritamente dependentes de outros, como por exemplo: `Sale`, `SaleItem`. Por motivos de organização, quando esse for o caso, sempre colocaremos o nome do modelo do qual ele depende antes do seu próprio nome. ex: `Product`, `ProductCategory`, `ProductSubcategory`.

---

## 3. Serializers

### 3.1. Herança

- Todo serializer de funcionalidade de regra de negócio **deve** herdar da classe base do projeto.
- **Serializers de visualização (leitura):** devem herdar de `apps.api.base.serializers.BaseSerpySerializer`.
- **Serializers de validação / criação / alteração (escrita):** devem herdar de `apps.api.base.serializers.BaseModelSerializer`.
- **Entradas sem model** (ex.: login): usam o `rest_framework.serializers.Serializer` padrão, com os campos declarados livremente.
- Serializers gerados na documentação OpenAPI (`inline_serializer`) não seguem essa regra.

### 3.2. Classe Meta

- Válida apenas para serializers DRF. Serializers Serpy não têm `Meta`.
- A `Meta` declara apenas `model` e `fields`.
- `fields` sempre lista os campos um a um. **Nunca** usar `"__all__"`.

### 3.3. Entrada e Saída

- **Serializer de escrita (DRF):** apenas recebe e valida os dados de entrada. **Nunca** declara campos read-only (`read_only=True`, `read_only_fields`, `SerializerMethodField`).
- **Serializer de leitura (Serpy):** tudo o que sai na resposta vem de um serializer de leitura. Dados de FKs e campos calculados são declarados via `MethodField`.
- Serializers aninhados (um serializer usado como field de outro) são **proibidos**. Cada serializer retorna estritamente o que precisa.
- Respostas que não representam um model (ex.: `refresh`, `access`, `exp` no login) usam um serializer Serpy próprio, sem model. Quando os dados forem um `dict`, usar `serpy.DictSerializer` (o `serpy.Serializer` lê atributos de objeto, não chaves).
- **Nunca** adicionar ou alterar campos manualmente no `serializer.data` na view.
- O uso de `select_related` e demais otimizações de queryset é obrigatório e será tratado em seção própria.

---

## 4. Views

Sempre utilizar uma `ModelViewSet` para quando o endpoint for uma representação do modelo e seus processos. ex:

```python
class SaleViewSet(BaseModelViewSet):
    def list(self, request, *args, **kwargs):
        ...

    def retrieve(self, request, *args, **kwargs):
        ...

    def create(self, request, *args, **kwargs):
        ...

    def destroy(self, request, *args, **kwargs):
        ...

    @action(...)
    def cancel(self, request, *args, **kwargs):
        ...

    @action(...)
    def duplicate(self, request, *args, **kwargs):
        ...

    @action(...)
    def finish(self, request, *args, **kwargs):
        ...

```

Usar `APIView` para quando não houver uma necessidade e organização tão complexa de endpoints. ex:

```python
class TokensView(APIView):
    def post(self, request, *args, **kwargs):
        ...

    def delete(self, request, *args, **kwargs):
        ...


class LoginView(APIView):
    def post(self, request, *args, **kwargs):
        ...
```

Actions padrão da `ModelViewSet` que não devem existir são sobrescritas retornando `Response(status=status.HTTP_405_METHOD_NOT_ALLOWED)`.

### 4.1. Herança

- Todo ModelViewSet **deve** herdar da classe base do projeto: `apps.api.base.views.BaseModelViewSet`.
- `APIView` é usada diretamente do DRF, sem classe base, de forma intencional: seu valor está na leveza e flexibilidade.

### 4.2. Filtros

- Todo viewset **deve** definir explicitamente um `filterset_class`.
- A classe fica no pacote `filtersets/` (um arquivo por domínio, símbolo reexportado via `__init__.py`), com sufixo `FilterSet` (ex.: `ProductFilterSet`).

### 4.3. Documentação OpenAPI

- A documentação OpenAPI (`extend_schema`, `extend_schema_view`, `inline_serializer`, etc.) **não deve** ser declarada diretamente no arquivo da view.
- **Obrigatório** declarar essa documentação em um módulo `views/docs/`, seguindo o mesmo padrão de pacote-por-domínio dos demais módulos (um arquivo por domínio, símbolo público reexportado via `__init__.py`).
- Um arquivo de docs corresponde a um domínio e pode documentar várias views desse domínio.
- Para cada view é exportado **um único decorator**, que concentra toda a documentação dela: tags (`extend_schema`) e a documentação de cada action (`extend_schema_view`).
- Nome do decorator: nome da view em snake_case + sufixo `_docs`, tratando `ViewSet` como uma única palavra (`viewset`). ex: `SaleViewSet` → `sale_viewset_docs`; `SaleItemViewSet` → `sale_item_viewset_docs`; `LoginView` → `login_view_docs`.
- Na view, a documentação é aplicada **apenas** com esse decorator. Nenhum outro decorator do drf-spectacular é permitido no arquivo da view.
- Toda action (padrão e customizada) deve ter `summary` e `description` em pt-br. Respostas de erro relevantes (ex.: 404, 409) devem ser documentadas.

**`views/docs/sales.py`:**

```python
from drf_spectacular.utils import OpenApiResponse, extend_schema, extend_schema_view

from apps.sales.serializers import SaleWriteSerializer


def sale_viewset_docs(view):
    """aplica a documentação openapi completa da view de vendas."""
    view = extend_schema(tags=["Vendas"])(view)

    return extend_schema_view(
        list=extend_schema(
            summary="Listar vendas",
            description="Retorna uma lista paginada de vendas.",
        ),
        create=extend_schema(
            summary="Criar venda",
            description="Cria uma nova venda.",
            request=SaleWriteSerializer,
            responses={201: OpenApiResponse(description="Venda criada com sucesso.")},
        ),
        cancel=extend_schema(
            summary="Cancelar venda",
            description="Cancela a venda indicada pelo `id`. Nenhum corpo de requisição é necessário.",
            request=None,
            responses={200: OpenApiResponse(description="Venda cancelada com sucesso.")},
        ),
        # ... demais actions seguem o mesmo padrão (obrigatório documentar todas)
    )(view)
```

**`views/docs/__init__.py`:**

```python
from apps.sales.views.docs.sales import sale_viewset_docs

__all__ = ["sale_viewset_docs"]
```

**`views/sales.py`:**

```python
from apps.sales.views.docs import sale_viewset_docs


@sale_viewset_docs
class SaleViewSet(BaseModelViewSet):
    ...
```

### 4.4. Endpoints

- Endpoints são **sempre** no plural, com todas as palavras no plural, separadas por `_`.
  - Endpoints de model: plural do nome do próprio model. ex: `Product` → `products`; `ProductCategory` → `products_categories`.
  - Endpoints sem model: plural do nome do recurso. ex: `tokens`.
  - Exceção: quando o endpoint for uma ação pura, usa-se o verbo. ex: `login`, `logout`.
- Tudo o que for autenticação fica sob o prefixo `auth/` (ex.: `auth/login`, `auth/logout`, `auth/tokens`). Não precisa ser a mesma view: normalmente são views separadas, registradas sob o mesmo prefixo.
- O `basename` do router é **sempre** declarado explicitamente, com a mesma regra de plural, mas separado por `-`. ex: `ProductCategory` → `products-categories`.
- Rotas aninhadas são o padrão para submodelos (ex.: `sales/{id}/sales_items/`), mas não são obrigatórias. São declaradas com `drf-nested-routers`.

### 4.5. Autenticação e Permissões

- Toda view **deve** declarar explicitamente `authentication_classes` e `permission_classes`. Nunca depender da configuração global ou da ausência de configuração.
- Permissões são verificadas por uma classe de permissões de model customizada (em `apps.api.base`), que liga cada action à sua permissão:

| Action | Permissão exigida |
|---|---|
| `list`, `retrieve` | `view_<model>` |
| `create` | `add_<model>` |
| `update`, `partial_update` | `change_<model>` |
| `destroy` | `delete_<model>` |
| action customizada | `can_<action>_<model>` |

- Todo endpoint/action que execute funcionalidade ou regra de negócio **deve** exigir uma permissão.
- Endpoints públicos (ex.: login) não exigem permissão, mas **devem** declarar isso explicitamente com `permission_classes = [AllowAny]` e `authentication_classes = []`.


## 5. Tests

Qualquer fixture, configuração ou dado de setup que precise ser escrito em mais de um teste deve ser extraído imediatamente para o `conftest.py` do menor escopo comum a esses testes.

- O `conftest.py` da raiz reúne o setup compartilhado entre apps e subapps, como usuário de autenticação, configurações padrão de teste (por exemplo, `DummyCache`) e registros comuns necessários aos testes.
- Para setup reutilizado somente pelos testes de um app, deve-se criar `apps/<app>/tests/conftest.py` e definir nele fixtures adicionais específicas desse app.

Os `conftest.py` de apps e subapps são estritamente aditivos: **em hipótese alguma podem sobrescrever, redefinir, substituir ou alterar qualquer fixture, hook, configuração ou comportamento definido pelo `conftest.py` da raiz**. Isso inclui declarar uma fixture ou um hook com o mesmo nome para sombrear o definido na raiz. Essa regra não tem exceções.

### 5.1. O que testar

Os handlers são a materialização da regra de negócio no código, por isso são o foco dos testes. Outros módulos (validators, permissions, managers, etc.) só devem ser testados quando contiverem regra de negócio própria.

Os testes verificam o **comportamento** (o contrato do handler), nunca a implementação:

- Teste apenas a função pública do handler. Funções auxiliares internas **não** têm testes próprios; elas são cobertas pelo teste da função pública que as usa.
- Verifique o resultado observável: o retorno da função e o **estado persistido no banco** (use `refresh_from_db()` antes das asserções), não o objeto em memória.
- Cubra o caminho feliz **e** cada verificação da regra (os casos em que o handler deve recusar a operação).
- Não verifique como o resultado foi obtido (chamadas internas, ordem de execução, quantidade de `save()`).

Assim, se o retorno ou o comportamento do handler mudar, o teste falha; se apenas a implementação mudar, o teste continua passando.

Antes de escrever os testes, o agente **deve** identificar as regras de negócio vitais para o funcionamento e a integridade do sistema, listá-las para o dev e confirmar quais serão cobertas.

```python
# apps/sales/handlers/cancel_sale.py
from django.core.exceptions import ValidationError

from apps.sales.models import Sale


def _build_cancel_observation(sale: Sale) -> str:  # auxiliar interna: sem teste próprio
    return "Canceled"


def cancel_sale(sale: Sale) -> Sale:
    if sale.status == "C":
        raise ValidationError("Sale is already canceled.")

    sale.status = "C"
    sale.observation = _build_cancel_observation(sale)
    sale.save()
    return sale


# apps/sales/tests/test_cancel_sale.py
import pytest
from django.core.exceptions import ValidationError

from apps.sales.handlers.cancel_sale import cancel_sale
from apps.sales.models import Sale


@pytest.mark.django_db
def test_cancel_sale(sale: Sale):
    result = cancel_sale(sale)

    sale.refresh_from_db()
    assert result.pk == sale.pk, "Deve retornar a venda cancelada."
    assert sale.status == "C", "A venda deve ficar com status cancelado no banco."
    assert sale.observation == "Canceled", "A observação de cancelamento deve ser gravada."


@pytest.mark.django_db
def test_cancel_sale_already_canceled(sale: Sale):
    sale.status = "C"
    sale.save()

    with pytest.raises(ValidationError):
        cancel_sale(sale)
```
