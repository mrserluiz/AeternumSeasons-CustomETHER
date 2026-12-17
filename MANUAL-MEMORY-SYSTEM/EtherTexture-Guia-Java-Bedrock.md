# EtherTexture — guia de texturas personalizadas em Java e Bedrock via Geyser

Atualizado em 17/12/2026. Consolidação técnica do EtherCraft para manutenção dos packs e investigação de regressões.

## Como o visual chega a cada cliente

| Camada | Java | Bedrock via Geyser |
| --- | --- | --- |
| Lógica de jogo | O plugin de origem controla identidade, efeitos, receitas e interações | O servidor Java continua controlando a lógica |
| Seleção visual de itens | Material base e componentes do ItemStack, como `minecraft:item_model` ou `minecraft:custom_model_data` | Geyser traduz a combinação registrada para um identificador Bedrock |
| Arquivos do cliente | Pack Java com `pack.mcmeta`, definições de item, modelos e texturas em `assets/` | Pack Bedrock com `manifest.json`, atlas, texturas e recursos de renderização próprios |
| Distribuição | Canal de resource pack do servidor Java ou provedor de pack do plugin | Pack Bedrock entregue pela instância Geyser que recebe a conexão |

Floodgate participa da autenticação. O Geyser faz a tradução de protocolo e carrega os mappings. Rainbow converte parte dos recursos Java para servir de base à edição Bedrock. Golden Pot nasceu para comparar e incorporar diferenças na base acumulada do EtherTexture. Ver [conteúdo customizado no Geyser](https://geysermc.org/wiki/geyser/custom-content/) e [memória do Golden Pot](https://github.com/mrserluiz/MANUAL-MEMORY-SYSTEM/blob/main/memories/Golden_Pot_Poject.md).

## Itens, ícones e modelos

1. Obtenha o item pelo fluxo normal do plugin. Compare material base, identidade persistente e componentes com um item vanilla de controle. Registre no catálogo a origem, identificador funcional, seletor visual, ID Bedrock e arquivos associados.
2. No Java, preserve os metadados funcionais ao aplicar o visual. O EtherTexture já registrou testes com `food_id` de Tomato e Onion do AeternumSeasons e `gem_id` da Ruby do Theosis. Na implementação histórica com Skript/SkBee, a camada visual aplicava `CustomModelData.floats[0]` pelo registro de itens. Exemplos históricos incluem Tomato 2301, Onion 2302 e Ruby 2315. Confira o registro ativo antes de reservar valores. Nome e lore podem variar por tradução e servem para apresentação.
3. Defina o mapping no schema da build instalada. No formato 2 documentado, use `type: definition` e `model` para corresponder a `minecraft:item_model`, ou `type: legacy` com `custom_model_data` para o seletor numérico correspondente. Para variantes com predicados, confira propriedade, tipo, índice e ordem no schema. O formato 1 histórico tem estrutura própria. Alterar apenas `format_version` deixa as entradas incompatíveis.
4. No pack Bedrock, confirme que `textures/item_texture.json` contém a chave escolhida pelo identificador ou por `bedrock_options.icon` e que a referência aponta para o PNG no caminho e na capitalização corretos. O `bedrock_identifier` identifica o item registrado. Um modelo 3D equipado também pode depender de attachable, geometria, materiais, animações ou render controllers. Teste inventário, mão, equipamento e drop quando aplicáveis.
5. Em menus que plugins recriam, teste abertura inicial, atualização da página e reabertura. O histórico do EtherTexture registra scanner para inventário e contêiner aberto. Para armazenamentos fechados e menus virtuais, confirme o caminho real de entrega.

Referências de schema: [itens atuais](https://geysermc.org/wiki/geyser/custom-items/) e [itens no formato 1](https://geysermc.org/wiki/geyser/custom-items-old/).

### Exemplo mínimo do vínculo Bedrock

Entrada ilustrativa para um item de teste cujo componente Java é `minecraft:item_model=ether:test_gem` e cuja base é `minecraft:echo_shard`:

```json
{
  "format_version": 2,
  "items": {
    "minecraft:echo_shard": [
      {
        "type": "definition",
        "model": "ether:test_gem",
        "bedrock_identifier": "ether:test_gem"
      }
    ]
  }
}
```

Correspondência no atlas `textures/item_texture.json`:

```json
{
  "resource_pack_name": "EtherTexture",
  "texture_name": "atlas.items",
  "texture_data": {
    "ether:test_gem": { "textures": "textures/items/test_gem" }
  }
}
```

Inclua `textures/items/test_gem.png` e uma definição Java de item que resolva para seu modelo. A camada de gameplay precisa entregar o ItemStack com a base e o componente usados no exemplo.

## Blocos, plantações, móveis e armaduras

- **Bloco colocado.** Um ícone no inventário e um bloco renderizado no mundo têm mappings distintos. Identifique bloco base e propriedades exatas de cada estado reservado. Confira orientação, variantes e preservação dos estados vanilla. Revise `geyser_block_mappings.json`, o atlas de terreno e as geometrias/texturas necessárias. Valide colisão e interação com o servidor. [Custom Blocks](https://geysermc.org/wiki/geyser/custom-blocks/)
- **Plantações.** Rainbow gerou uma referência para estados de `minecraft:mangrove_propagule` com `only_override_states: true` nos casos de tomate, cebola e arroz. Compare a lista com os estados realmente reservados pelo plugin. Teste plantar, crescer, quebrar, colher, recarregar chunk e colocar a variante vanilla. Se houver entidade visual vinculada, teste também remoção e restauração do visual.
- **Móveis e entidades.** Descubra se o visual do CraftEngine vem de bloco, entidade ou display. Teste escala, rotação, interação, hitbox e visibilidade após reconexão. Para a fauna, cavalo/burro com uma representação personalizada segue como proposta. Trocar a textura base vanilla pode afetar todas as entidades da mesma espécie. [Memória da fauna](https://github.com/mrserluiz/MANUAL-MEMORY-SYSTEM/blob/main/memories/EtherCraft_Fauna_Customizada.md)
- **Armaduras.** Valide ícone individual, equipamento renderizado e variantes de trim. Conversão histórica registrou as quatro peças Topaz sobre chainmail com `asset_id: default:topaz` e variantes de trim. A renderização Bedrock desse conjunto ficou pendente naquele registro.
- **NPCs e GUI.** No tutorial da Zio, o balão apareceu no Bedrock durante o teste no porto. O mesmo teste no celular deixou de mostrar o nome e “Click em Mim” que apareciam no Java. Um título por textura acima da cabeça ficou como proposta. Testar dois jogadores em fases diferentes, mudança de fase, afastamento e retorno detecta duplicação ou público incorreto. [Memória da Zio](https://github.com/mrserluiz/MANUAL-MEMORY-SYSTEM/blob/main/memories/Zio_Tutorial.md)

## Cores de biomas Terra2, Hydraxia e Aether

Use Java como referência visual e registre o ID exato do bioma Terra2 junto de sua tradução para Bedrock. Preserve calibrações globais e específicas por ID para grama, folhagem e água. Verifique o ID efetivamente observado no chunk ao aproximar-se antes de alterar o PNG ou a configuração. Compare a mesma posição, após reconexão, em chunks recém-gerados e existentes, com os mesmos blocos de teste. Confira água (cor e transparência), grama, folhas tintáveis e folhas de cor própria. Valide neblina em teste separado, pois a paridade de cor de água ou vegetação não comprova suporte ao fog. A documentação Terra2 orienta usar mundo de teste separado do principal. [Memória Terra2](https://github.com/mrserluiz/Terra2.0/blob/main/investigacao/MANUAL-MEMORY-SYSTEM/Manual_Memory_System%28Terra2%29.md)

## Atualização incremental de packs

1. Arquive o ZIP Java, ZIP/MCpack Bedrock e mappings da última distribuição funcional como um conjunto. Registre versões do Paper, Geyser, clientes, plugins e conversor, além dos hashes dos arquivos.
2. Exporte o pack Java efetivo, com assets CraftEngine e EtherTexture que entram na build, e teste no Java. Rode Rainbow em uma pasta de trabalho. Os caminhos históricos `resourcepacks/pack.testes.craft_engine/` e `resourcepacks/custom_mappings_craft_engine/` são saídas de trabalho.
3. Compare com o pack Bedrock principal e com o mestre `resourcepacks/custom_mappings/geyser_item_mappings.json`. Faça a comparação dos mappings pelo material Java e pelo seletor completo (modelo, CMD e predicado conforme o schema). Revise colisões de identificadores Bedrock, de condição de seleção e de caminhos. Uma saída Rainbow parcial já deixou itens legados de fora.
4. Mescle estruturalmente `texture_data` em `item_texture.json` e `terrain_texture.json`. Inclua dependências transitivas de cada entrada, como PNG, geometria, attachable, animação e render controller. Mesmo caminho e mesmo hash são duplicatas. Mesmo caminho com conteúdo diferente exige revisão. Preserve entradas antigas ausentes na conversão, incluindo plantações e arquivos protegidos.
5. Gere numa saída separada. Para uma atualização do mesmo pack Bedrock, mantenha os UUIDs do header e do módulo e incremente a versão de acordo com a identidade do pack. Garanta `manifest.json` na raiz do arquivo compactado e verifique `min_engine_version`. Se houver packs adicionais, revise sobreposição de chaves e de arquivos.
6. Instale no ambiente de testes. No Geyser-Spigot, o pack Bedrock em `.zip` ou `.mcpack` vai na pasta `packs/` do Geyser. Os JSONs vão em `custom_mappings/` no diretório de configuração da mesma instância. Confirme `gameplay.enable-custom-content: true` no schema vigente. Reinicie a instância, confira logs e reconecte os clientes. No Java confirme que chegou o ZIP correspondente à mesma revisão.
7. Compare um cliente Bedrock que já recebeu a versão anterior com um cliente limpo. Se houver regressão, restaure pack e mappings da mesma revisão e confirme o download e a renderização nos clientes. Se o cliente conservar uma versão superior, valide a limpeza do cache local ou publique os assets restaurados com versão incrementada.

Fontes: [entrega de packs no Geyser](https://geysermc.org/wiki/geyser/packs/), [mappings e configuração](https://geysermc.org/wiki/geyser/custom-content/) e [manifesto Bedrock](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/manifestreference/header?view=minecraft-bedrock-stable).

## Diagnóstico rápido

| Sintoma | Primeiro teste |
| --- | --- |
| Java mostra o item vanilla | Conferir componente real no item entregue e resolução modelo → textura no pack Java ativo |
| Java funciona e Bedrock mostra o item vanilla | Conferir carregamento do mapping, item base e seletor exatos antes de alterar o PNG |
| Bedrock mostra visual ausente ou errado | Conferir correspondência de identificador/ícone → atlas → PNG e o pack efetivamente entregue. Para item equipado, conferir attachable |
| Só funciona em cliente limpo | Comparar UUID/version, confirmar que o ZIP correto foi servido e verificar cache ou sobreposição de packs |
| Ícone funciona e o bloco no chão aparece vanilla | Verificar mapping do estado colocado e atlas de terreno |
| Item antigo some após converter um novo | Comparar o mestre com a saída Rainbow e revisar entradas e dependências que ficaram de fora |
| Bioma muda de cor ao aproximar | Conferir ID de bioma no chunk e tradução/cor enviada ao Bedrock na mesma posição |

### Casos registrados

- **Horse Up.** `minecraft:experience_bottle` com CMD 2330 apareceu como frasco vanilla no Bedrock, embora `horseUp.png` existisse e tivesse 16×16. Outros mappings legados funcionaram. Foram levantadas hipóteses de seleção do pack/cache e de registro do identificador no atlas/estrutura Bedrock. Alterações arbitrárias no identificador fizeram o item sumir. A memória deixa a causa final em aberto.
- **CraftEngine + Rainbow.** O teste de conversão produziu um mapping unificado em formato 2 com 18 materiais Java e JSON válido. A saída incluiu Picareta Celeste, Topaz Bow, peças Topaz e 16 entradas com base `minecraft:nether_brick`. Validação de sintaxe e conversão não comprovam a renderização simultânea em servidor.
- **Amostra para aceitar uma atualização.** Em Java e Bedrock, compare um item EtherTexture antigo, o Horse Horn, uma gema Theosis, um item CraftEngine novo, Topaz equipado, uma crop com todos os estágios e um bloco ou móvel colocado. Inclua um controle vanilla e teste reconexão. Registre item/estado, versões, posição ou contexto, resultado e imagem ou log. Marque pendente todo fluxo que ainda não foi reproduzido.

## Continuidade

A [memória histórica do EtherTexture](EtherTextureMemory.md) registra os testes originais do pipeline, do CMD e do Horse Up. Golden Pot documenta o merge acumulativo, Terra2 cobre biomas, e Zio e Fauna preservam os testes e propostas de representação. Este guia consolida esses registros e a documentação pública. A sessão de 17/12/2026 verificou as fontes e a gravação do guia. A instalação em Paper/Geyser e a renderização nos clientes dependem da matriz de testes acima.
