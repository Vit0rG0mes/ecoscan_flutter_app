# EcoScan

Aplicativo Android que identifica plantas pela câmera do celular. O usuário fotografa a planta, um modelo de visão computacional indica a espécie mais provável e o resultado pode ser salvo no histórico e em uma biblioteca pessoal.

Projeto em equipe da disciplina de Engenharia de Software do mestrado em Ciência da Computação da UFC (2026).

## Funcionalidades

- **Identificação pela câmera:** a foto é enviada à API, que devolve a planta, a confiança e até três alternativas.
- **Histórico e biblioteca:** registros com imagem, salvos por usuário no banco de dados.
- **Conta:** cadastro, login, recuperação de senha por código, edição de perfil e exclusão definitiva da conta.
- **Sessão segura:** tokens de acesso e de renovação guardados no armazenamento seguro do aparelho.

## Modelo de identificação

O classificador é um YOLO11s treinado com o dataset Plant Classification, do Kaggle. Ele reconhece cinco plantas: bananeira, cafeeiro, coqueiro, mangueira e tomateiro.

No conjunto de teste, a acurácia top-1 foi de **91,75%** ([metadados do modelo](api/ecoscan/model_metadata.json)).

**Limitações**

- O modelo só conhece essas cinco classes. Fotos de outras plantas podem ser associadas a uma delas; o limiar de confiança de 60% reduz esse erro, mas não o elimina.
- É um modelo de classificação: a foto deve mostrar uma planta principal.

O treinamento está descrito em [machine_learning](machine_learning/README.md).

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Aplicativo | Flutter, Dart |
| API | Python, FastAPI, SQLAlchemy, Alembic |
| Banco de dados | PostgreSQL |
| Aprendizado de máquina | YOLO11 (Ultralytics) |
| Infraestrutura | Docker Compose, Caddy, Render |

## Estrutura

```text
lib/               Aplicativo Flutter
test/              Testes do aplicativo
api/ecoscan/       API, modelos de dados e migrações
api/tests/         Testes da API
machine_learning/  Treinamento do classificador
docs/              Guias de publicação
```

## Como executar

### 1. API

Requer Docker e o arquivo do modelo treinado, `best.pt`, que não é versionado.

1. Copie `api/.env.example` para `api/.env`.
2. No `api/.env`, defina `POSTGRES_PASSWORD`, `SECRET_KEY` e o caminho do modelo em `ECOSCAN_MODEL_HOST_PATH`.
3. Inicie os serviços:

```bash
cd api
docker compose up -d --build
```

A API fica em `http://localhost:8000`, com documentação interativa em `/docs`. Outras formas de execução estão no [guia da API](api/PLANT_SERVER.md).

### 2. Aplicativo

Requer o Flutter SDK e um aparelho ou emulador Android.

```bash
flutter pub get
flutter run
```

Em modo debug, o aplicativo encontra a API sozinho quando o celular e o computador estão na mesma rede Wi-Fi. Para usar uma API publicada, informe o endereço HTTPS:

```bash
flutter run --dart-define=ECOSCAN_API_BASE_URL=https://endereco-da-api
```

## Testes

Aplicativo:

```bash
flutter analyze
flutter test
```

API, com as dependências de `api/ecoscan/requirements.txt` instaladas:

```bash
cd api
python -m unittest discover -s tests
```

## Documentação

- [Guia da API](api/PLANT_SERVER.md)
- [Publicação da API no Render](docs/RENDER.md)
- [Geração do release Android](docs/RELEASE.md)
- [Política de privacidade](PRIVACY_POLICY.md)
- [Exclusão de conta](ACCOUNT_DELETION.md)
