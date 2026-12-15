# Adaptive engineering and evaluation review — esp32-sumo-robot

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README: concluded academic autonomous ESP32 robot; ultrasonic sensing, edge detection, PWM motors and safety priority.

## Method selection and rationale
Use state-machine/model-based verification and selective TDD for edge-priority/control invariants; simulation and real bounded arena trials for sensors and traction. Characterization before maintenance; no automatic port/migration.

## Candidate qualification scenarios
When opponent and boundary observations coexist, edge safety must dominate as specified; compare timing and sensor noise over repeat trials, invalid distance and loss of signal. Verify physical behavior only with authorized safe arena, no claims from host mocks.

## Boundaries and next evidence
Preserve source and historical maturity, separate design assumptions from hardware results; do not add complex agent runtime or claim competition performance.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/unit-tests.html
- https://standards.ieee.org/ieee/29119-4/7500/

## Preservation-oriented verification (NOT_RUN)

Recover original rule table and documented priority before evaluating controller. In a synthetic input trace, simultaneous boundary and opponent indications must resolve according to the existing approved priority; missing/invalid sensor data must not be treated as proof of a safe arena. Observe controller output on fixture, then separately record physical bench evidence only with operator authorization and a safely restrained setup. Record build revision, input trace and expected/observed state; do not tune or expand real combat capability in this proposal. Existing academic baseline remains intact. [NASA V&V](https://www.nasa.gov/reference/5-0-product-realization/).

### Auditoria de maturidade e escopo acadêmico (2026-12-15)

Baseline `c6fdc5033f5bf8830b7a345ac35637ae2065a6bd`, 13 blobs. [README.md, linhas 12–48](https://github.com/Soturine/esp32-sumo-robot/blob/c6fdc5033f5bf8830b7a345ac35637ae2065a6bd/README.md#L12-L48) afirma projeto acadêmico concluído, ajustes de publicação, ausência de métricas/resultados de competição inventados, controle discreto e prioridade de borda. Inventário aponta src/main.c; implementação não foi inspecionada integralmente. Não converter proposta de metodologia em obrigação de reconstruir protótipo concluído.

Caso exista manutenção autorizada: caracterizar a regra de prioridade e parada segura antes de refatorar, usar sequência de sensores sintéticos, testar fronteiras e timeout, checar transições de estado sem fixar o caminho interno. Qualificar firmware compilado, teste em bancada e observação física separadamente, com proteção de pessoas/equipamento. Não otimizar força, colisão ou comportamento agressivo nesta auditoria; foco segurança, preservação e documentação. Métodos: revisão de requisitos, análise de estados, teste de integração controlado e registro de experimento. Pesquisa atual de ESP-IDF e segurança de bancada conforme necessidade. Nenhuma medição/teste ou alteração de código. NOT_RUN.
