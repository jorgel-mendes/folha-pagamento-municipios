# Como recriar os dados brutos (competência 202512, RAIS 2025)

Os brutos em `dados/bronze/` foram apagados para liberar espaço. Fontes conferidas em 27/12/2026.
O passo a passo geral está em [pipeline/README.md](pipeline/README.md).

## Passo a passo

Requisitos: macOS ou Linux, `uv`, `curl`, `unzip` e cerca de 45 GB livres.
As versões das bibliotecas Python não são fixadas.

1. Confirme que `dados/bronze/estatico/` ainda tem `POPSBR25.zip` e `ibge_municipios.json`.
2. Atualize o código (`git pull`). O `main` remoto pode ter mudanças de cálculo posteriores.
3. Rode as três camadas. **Não use `--force`**: ele sobrescreve os arquivos preservados.

```bash
uv run pipeline/01_bronze.py && uv run pipeline/02_silver.py && uv run pipeline/03_gold.py
```

O `01_bronze.py` regrava `ibge_municipios.json` mesmo sem `--force` (veja abaixo).
Faça uma cópia antes e restaure depois que ele terminar, antes do `02_silver.py`, se quiser o resultado idêntico.

4. Compare `dados/gold/202512/validacao.md` com a versão do git e confira os arquivos (lista no fim).

## O que não dá para baixar igual (preservado em `dados/bronze/estatico/`)

| Arquivo | Motivo |
|---|---|
| `POPSBR25.zip` | O DATASUS republicou em 16/12/2026. O atual tem 8.334.975 bytes; o usado aqui, 4.750.600. O conteúdo novo não foi comparado. |
| `ibge_municipios.json` | O IBGE renomeou o município 2104552: "Governador Edison Lobão" virou "Ribeirãozinho do Maranhão". |

`POP25.dbf` e `POP25.csv` são extraídos do zip pelo `02_silver.py`.

## Fontes dos arquivos apagados

| Fonte | Situação em 27/12/2026 |
|---|---|
| RAIS 2025, sete `.7z` (FTP do MTE) | No ar, mesmos tamanhos |
| INSS, benefícios emitidos | No ar, mesmo tamanho. O pacote no CKAN mudou de nome; `pipeline/config.py` foi corrigido |
| INSS, agregado nacional | No ar, mesmo tamanho |
| Bolsa Família (Portal da Transparência) | No ar, mesmo tamanho |
| CadÚnico (SAGI/MDS) | No ar, mesmas linhas |

Tamanho igual não garante conteúdo igual. Os órgãos podem republicar ou mover os arquivos:
confira os SHA-256 abaixo. A pasta `extraido/` é recriada a partir dos `.7z`.

## SHA-256 dos arquivos originais

Verificação (arquivos apagados e preservados):

```bash
sed -n '/^```sha256$/,/^```$/p' RECRIAR_DADOS.md | sed '1d;$d' | shasum -a 256 -c
```

```sha256
47e19bdcde4afb8346e16d798ad7b8cd0255e11d6bf6c6b11c9a454d6e378e65  dados/bronze/202512/bolsa_familia_202512.zip
8c75c95e9128894bee9cbc11ff03fd7950cfeb62ebdb576ba2f99ebd8a07dee0  dados/bronze/202512/cadunico_202512.csv
22d3dbbf95d650931f8be46145e703ae4bd76186a0ba05ef2fe0c99f53d31112  dados/bronze/202512/inss_agregado_202512.xlsx
9d6565875e3e1f8f243de2963e222d9414fdf22dfe0c3cb59118854ee2f34527  dados/bronze/202512/inss_emitidos_202512.zip
1b39018193b785f62f8c52e060761b5f11c8759393b4d26aa25e9f1b208400e0  dados/bronze/estatico/POPSBR25.zip
b6c238e87e1c9709d0d88e652ee3bc5b827ba014db8d2f8c9af7bb12adce8adc  dados/bronze/estatico/ibge_municipios.json
0e4459ee90c0219d9b40b9d6129e494034b8d6cd4dbe86eeb1f49e54f964d724  dados/bronze/rais_2025/RAIS_VINC_PUB_CENTRO_OESTE.7z
d9c4e359fa16c6a1f929f49c8aec0201a9fbfb801964dc2e27032914924f1f15  dados/bronze/rais_2025/RAIS_VINC_PUB_MG_ES_RJ.7z
dfd32817429cb732963b538d987c1537b12e119e81f667c3f7ffeb279ec0c201  dados/bronze/rais_2025/RAIS_VINC_PUB_NI.7z
4366dda32c86e5fdb16f62b09028c7c693852f9b44118cd5536d79613eced089  dados/bronze/rais_2025/RAIS_VINC_PUB_NORDESTE.7z
c7deb880bf43db4e0250c1cba20a84a61dcedc6d1888a0687a18b01483ce2e29  dados/bronze/rais_2025/RAIS_VINC_PUB_NORTE.7z
d19f924d71578c782408678888ee59d89b05688e3b31babc1f174d06270d29df  dados/bronze/rais_2025/RAIS_VINC_PUB_SP.7z
c537caaaa8318b04e6f4cbbc7e59b130988668b7ea58ce67a0ab2caebf2f5bd0  dados/bronze/rais_2025/RAIS_VINC_PUB_SUL.7z
```
