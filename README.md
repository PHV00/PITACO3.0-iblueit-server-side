# I Blue It 5.0 Server Side — extensão PITACO 3.0

API HTTP do ecossistema [UDESC-LARVA](https://github.com/UDESC-LARVA), estendida para aquisição, persistência e consulta de dados PITACO 3.0. [Portal e RFC](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal) · [Arquitetura](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/blob/main/docs/ARQUITETURA.md) · [Observabilidade](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/blob/main/docs/OBSERVABILIDADE.md).

## Contribuição e arquitetura

Azure Functions, Node.js, Mongoose e MongoDB Atlas. A extensão incorpora contratos de sessão PITACO, quatro séries (fluxo, BPM, SpO₂ DEMO e RED/IR), persistência idempotente por execução e endpoints de leitura. SpO₂ DEMO é experimental, não calibrada e sem finalidade clínica. O modelo legado com index.js e function.json permanece; o deploy documentado utiliza Node.js 22 e Azure Functions Runtime 4.

## Executar localmente

- Instale Node.js 22 e Azure Functions Core Tools 4.x.
- Copie `local.settings.template.json` para `local.settings.json` e configure armazenamento, MongoDbAtlas e serviços auxiliares de um ambiente de teste autorizado. Não publique credenciais. Ajuste CORS à origem autorizada.

```bash
npm ci
npm test
npm start
```

API local: http://localhost:7071/api.

## Documentação e qualidade

- [Contrato de leitura](docs/PITACO3_READ_API.md) · [Testes](docs/PITACO3_BACKEND_TESTING.md) · [Marco 04](docs/MARCO_04_ENCERRAMENTO.md)
- [Azure Functions v4](docs/AZURE_FUNCTIONS_V4_DEPLOY.md) · [CI/CD](https://github.com/PHV00/PITACO3.0-iblueit-server-side/actions) · [Sonar](docs/SONAR_SCOPE_PORTFOLIO.md)
- [Postman original](https://documenter.getpostman.com/view/10306115/Uz5DoweB) e coleção em utils/ (referências históricas).

## Ecossistema e autoria

[Jogo](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow) · [Firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE) · [Frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts).

O código original e a pesquisa são atribuídos ao UDESC-LARVA. A [MIT License](LICENSE) original e seu aviso de copyright permanecem inalterados. A contribuição PITACO 3.0 é atribuída ao autor da RFC.
