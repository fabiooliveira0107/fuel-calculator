## == Calculadora de Custo de Viagem - Fuel Calculator ===


## Sobre o Projeto:

A Calculadora de Combustível é um aplicativo para Android desenvolvido em Android Studio com a Linguagem de Programação Kotlin. A ferramenta é intuitiva e tem o objetivo de oferecer para viajantes/motoristas os custos estimados deslocamentos e viagens com base na distância percorrida, no consumo médio do veículo e no preço combustível.

O projeto foi construído com foco em boas práticas de desenvolvimento Android, garantindo uma experiência de usuário (UX) fluída, validação segura de dados e controle rigoroso da pilha de navegação.

---

## Funcionalidades:

* Fluxo Intuitivo em Etapas: Navegação guiada dividida em telas claras (*Início → Distância → Consumo → Preço → Resultado*).

* Validação de Inputs: Tratamento de campos obrigatórios e conversão segura de valores numéricos (toDoubleOrNull()) para evitar falhas por entradas vazias ou inválidas.

* Formatação Regional: Exibição dos valores finais adaptada ao padrão monetário brasileiro (R$) e unidades de medida claras (km, km/l).

* Gerenciamento Avançado da Back Stack: Uso estratégico de Intent flags no botão "Calcular novamente", limpando o histórico de telas antigas e evitando loops de navegação.

* Controle do Botão Voltar: Interceptação personalizada do gesto/botão físico de voltar (onBackPressedDispatcher) na tela de resultado com finishAffinity(), encerrando a aplicação de forma limpa sem retornar a etapas já concluídas.

---

"" Tecnologias Utilizadas no Projeto:

* Linguagem: Kotlin
* IDE: Android Studio
- Activities
- **Interface (UI) com XML:**
  - TextView
  - EditText
  - Button
  - Toolbar (navegação superior)
- Validação de campos
- **Navegação entre telas com Intent e Flags** (prevenção de loops)
- **Passagem de dados entre telas com Bundle**
- Controle do botão voltar (onBackPressedDispatcher)
- Formatação monetária (R$)
- Organização básica de layouts e telas

---

Licença:

Este projeto está sob a licença MIT.
