# nugget-machine-3thousand-kill-master-0800

Trabalho da disciplina de Modelagem de Software Seguro: a análise de segurança de uma plataforma de impressão 3D sob demanda, desde a modelagem de ameaças até o pipeline DevSecOps.

- artigo disponível publicamente no repositório e no overleaf: [link overleaf](https://www.overleaf.com/project/6b08e04a390ee1f5871f2173/share#35542d56b743386d8986248b9407aa12f6a2e83e392e03f1)
- slides disponível publicamente no repositório e no google slides: [link google slides](https://docs.google.com/presentation/d/15MTsQoV4o9fG3jf9Zvz14rJCz-rtuQPF9PcCKeBOT3Y/edit?usp=sharing)

**Integrantes:**

* Arthur Faria Silva
* Gustavo Duarte Ventino

**Repositório:** <https://github.com/Tutu4000/modelagem-software-seguro>

## O sistema

Clientes enviam um arquivo 3D (STL) e, se precisarem de montagem, um desenho técnico em PDF. Depois escolhem material, cor, qualidade e acabamento e recebem um orçamento calculado após o fatiamento e a análise de manufaturabilidade (DFM). Por fim, pagam e acompanham a produção e a entrega. A equipe interna usa um painel próprio:

* técnicos revisam os projetos e operam as impressoras;
* o suporte atende os clientes;
* administradores cuidam de preços, materiais e contas.

O ativo mais sensível são os projetos dos clientes, que podem conter segredos industriais ainda não patenteados.

## Etapas

|Etapa|Entregável|Arquivos|Status|
|-|-|-|-|
|1|Casos de abuso e modelagem de ameaças com STRIDE|[docs/etapa-1-ameacas-stride.md](docs/etapa-1-ameacas-stride.md)|Concluída|
|2|Análise, priorização e tratamento de riscos com o NIST CSF 2.0|[docs/etapa-2-riscos-nist.md](docs/etapa-2-riscos-nist.md)|Concluída|
|3|Projeto de uma arquitetura segura|[docs/etapa-3-arquitetura-segura.md](docs/etapa-3-arquitetura-segura.md) e [diagramas/etapa-3/](diagramas/etapa-3/)|Concluída|
|4|Código seguro e testes de segurança|[docs/etapa-4-codigo-seguro.md](docs/etapa-4-codigo-seguro.md) e [codigo/etapa-4/](codigo/etapa-4/)|Concluída|
|5|Verificação de vulnerabilidades|[docs/etapa-5-verificacao-vulnerabilidades.md](docs/etapa-5-verificacao-vulnerabilidades.md) e [evidencias/etapa-5/](evidencias/etapa-5/)|Concluída|
|6|Monitoramento e detecção de intrusões|[roteiros/etapa-6-deteccao-de-intrusoes.md](roteiros/etapa-6-deteccao-de-intrusoes.md)|Concluída|
|7|DevSecOps e apresentação final|[roteiros/etapa-7-devsecops-e-video-final.md](roteiros/etapa-7-devsecops-e-video-final.md)|Concluída|
|-|Artigo (template SBC ou IEEE)|-|Concluída|

**Resultados até agora:**

* **Etapa 1:** 22 ameaças, cobrindo as seis categorias do STRIDE, e 8 casos de abuso.
* **Etapa 2:** 26 riscos, sendo 6 críticos, 7 altos, 12 médios e 1 baixo. Eles são tratados por 22 controles mapeados para as funções do NIST CSF 2.0, com responsável, forma de verificação e risco residual estimado para cada risco.
* **Etapa 3:**
  * 3 requisitos de segurança verificáveis, derivados dos riscos críticos R14, R22 e R20;
  * as vulnerabilidades correspondentes mapeadas na CWE e na OWASP (Top 10:2025, API Security Top 10:2023 e ASVS 5.0.0);
  * três diagramas em Mermaid: uma versão enxuta da arquitetura, a versão completa dos fluxos, com cinco fronteiras de confiança, e a visão em blocos de construção;
  * notas sobre a escala horizontal e o efeito dela nos controles;
  * cuidados transversais: segredos, ambientes, dados de teste, idempotência e versionamento de regras;
  * 3 decisões de arquitetura justificadas, com as operações críticas do painel e a cobertura das seis categorias do STRIDE.
* **Etapa 4:**
  * 2 práticas de código seguro em Go: autorização por objeto (RS01) e validação do upload de STL (RS03);
  * 9 testes de segurança, escritos e commitados antes da implementação;
  * respostas de erro no formato Problem Details (RFC 9457), sem expor a causa interna;
  * dependências verificadas com o govulncheck;
  * um [backlog](codigo/etapa-4/BACKLOG.md) que leva o resto da arquitetura da Etapa 3 para o código.
* **Etapa 5:**
  * 4 rodadas do OWASP ZAP contra o próprio sistema: três automáticas, na API e no app do cliente, e uma dirigida, que inclui o painel interno;
  * 5 achados analisados: cabeçalhos de segurança ausentes (corrigido), um SQL Injection que era falso positivo, dois dos testes manuais extensivos, confirmados no código, que o ZAP não alcança (estouro de inteiro no preço e negação de serviço pelo upload), e um erro interno por byte nulo no endereço, que a varredura dirigida provocou;
  * cada correção tem um teste que falha no código anterior.
* **Etapa 6:**
  * roteiro de detecção com o Wazuh como SIEM, lendo os eventos de segurança que a aplicação já grava em JSON;
  * 3 regras de detecção em XML do Wazuh (enumeração de IDs, abuso de upload e acesso ao painel fora do horário), mais duas extras, com notificação e resposta automática só onde o falso positivo custa pouco;
  * resposta a incidentes com a revogação de contas pelo painel;
  * as mesmas regras já rodam no Grafana do ambiente local, e os testes de ponta a ponta disparam duas delas.
* **Etapa 7:**
  * pipeline DevSecOps em oito momentos, com seis condições que barram a mudança;
  * o pipeline roda localmente com `just ci` e `just ci-full`, imposto por um hook de `pre-push`, sem servidor de integração contínua;
  * roteiro da apresentação final, com o CA01 como fio condutor.
* **Ambiente para a Etapa 5 (marco M2 do backlog):**
  * o sistema roda no Docker Compose: nginx com TLS, réplicas da API, worker isolado, PostgreSQL, banco de auditoria separado, RabbitMQ e Garage;
  * testes de ponta a ponta para os aceites;
  * lint de segurança com gosec, govulncheck e gitleaks;
  * a varredura do ZAP com um único comando. Veja [codigo/etapa-4/README.md](codigo/etapa-4/README.md).

## Estrutura do repositório

```text
docs/        documentos das Etapas 1 a 5
diagramas/   imagens e arquivos-fonte dos diagramas
codigo/      implementação ou pseudocódigo e testes da Etapa 4
evidencias/  capturas de tela e relatório da verificação da Etapa 5
roteiros/    roteiros das Etapas 6 e 7
```

O enunciado completo está em [orientacoes_trabalho_final.md](orientacoes_trabalho_final.md).
