# Wiki do Sistema de Monitoramento IoT para Ambientes Acadêmicos

## Índice

1. [Visão Geral do Projeto](#visão-geral-do-projeto)
2. [Arquitetura do Sistema](#arquitetura-do-sistema)
3. [Instalação e Configuração](#instalação-e-configuração)
4. [Hardware e Sensores](#hardware-e-sensores)
5. [API e Endpoints](#api-e-endpoints)
6. [Frontend e Componentes](#frontend-e-componentes)
7. [Sistema de Alertas](#sistema-de-alertas)
8. [Desenvolvimento e Contribuição](#desenvolvimento-e-contribuição)
9. [Troubleshooting](#troubleshooting)
10. [Roadmap e Melhorias Futuras](#roadmap-e-melhorias-futuras)

---

## Visão Geral do Projeto

Sistema completo de monitoramento em tempo real para ambientes acadêmicos, desenvolvido como trabalho de conclusão de curso. O sistema detecta e alerta sobre situações de desperdício energético em laboratórios universitários, especificamente quando equipamentos como ar condicionado ou sistemas de iluminação permanecem ativos sem presença humana.

A solução integra hardware embarcado de baixo custo (ESP32 com sensores) com uma plataforma web moderna, permitindo monitoramento contínuo, análise histórica e geração automática de alertas. O sistema foi desenvolvido para ser escalável, permitindo o monitoramento simultâneo de múltiplos laboratórios através de uma interface unificada.

A arquitetura implementada separa claramente as responsabilidades entre hardware (coleta de dados) e software (processamento e apresentação), facilitando manutenção e expansão futura. O sistema foi projetado inicialmente para monitorar os laboratórios do Bloco E da UTFPR-CM (E100 a E107), com o laboratório E105 servindo como protótipo ativo durante o desenvolvimento.

---

## Arquitetura do Sistema

O sistema é composto por três camadas principais: hardware (sensores e microcontrolador), backend (armazenamento e API) e frontend (interface e processamento de alertas).

### Camada de Hardware

O ESP32 atua como dispositivo de telemetria, realizando leituras periódicas dos sensores e transmitindo dados brutos para o servidor via HTTP REST. Esta abordagem simplifica o firmware, que não precisa implementar lógica complexa de processamento.

### Camada de Backend

O backend utiliza Next.js com PostgreSQL (Neon Database), atuando como repositório de dados. Recebe e armazena leituras dos sensores sem processar lógica de alertas, implementando limpeza automática de registros antigos para otimizar performance.

### Camada de Frontend

O frontend concentra toda a inteligência de negócio. A lógica de alertas é processada no cliente através do hook `useAlertSystem`. A cada 3 segundos, o frontend busca dados atualizados e aplica a lógica de alertas. A interface utiliza React 18, TailwindCSS e Radix UI.

### Fluxo de Dados

1. ESP32 realiza leituras a cada 5 segundos
2. Dados enviados via HTTP POST para `/api/gravar`
3. Backend valida e armazena no PostgreSQL
4. Frontend consulta `/api/atual` e `/api/historico` a cada 3 segundos
5. Hook `useAlertSystem` processa dados e gera alertas
6. Interface atualizada com novos dados e alertas

---

## Instalação e Configuração

### Pré-requisitos

- Node.js 20.3.0 ou superior
- pnpm ou npm
- Conta Neon Database (ou servidor PostgreSQL)
- ESP32 DevKit V1
- Sensores: DHT11, LDR e PIR HC-SR501
- Arduino IDE ou PlatformIO

### Instalação do Frontend

```bash
git clone https://github.com/ArthurCandido/monitoramento-iot-TCC.git
cd monitoramento-iot-TCC
pnpm install
```

Crie arquivo `.env.local`:

```env
POSTGRES_URL=sua_url_de_conexao_postgresql
NEXT_PUBLIC_API_URL=http://localhost:3000
```

Execute em desenvolvimento:

```bash
pnpm dev
```

Acesse `http://localhost:3000`.

### Configuração do Banco de Dados

Inicialize o banco através do endpoint `/api/init-db` ou execute o schema em `lib/db-setup.sql`. A tabela principal `sensor_data` armazena todas as leituras dos sensores com timestamps.

### Configuração do ESP32

No Arduino IDE, adicione a URL do gerenciador ESP32 em Preferências:

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

Instale as bibliotecas: DHT sensor library (Adafruit) e ArduinoJson (Benoit Blanchon).

Configure no código `codigo-ESP/ESP32_code.ino`:

```cpp
const char* ssid = "NOME_DA_SUA_REDE_WIFI";
const char* password = "SENHA_DA_REDE";
String serverName = "https://seu-dominio.vercel.app/api/gravar";
```

### Esquema de Conexões

**DHT11**: VCC→3.3V, GND→GND, DATA→GPIO 22 (resistor pull-up 10kΩ recomendado)

**LDR**: Terminal→3.3V, outro terminal→GPIO 34 via divisor de tensão com resistor 10kΩ para GND

**PIR HC-SR501**: VCC→5V, GND→GND, OUT→GPIO 23 (ajustar potenciômetros para máxima sensibilidade)

**LED (opcional)**: Anodo→GPIO 2 via resistor 330Ω, Catodo→GND

Nota: Durante testes, foi necessário adicionar capacitores de filtro na alimentação do PIR para resolver interferência eletromagnética do Wi-Fi.

---

## Estrutura do Código

O projeto segue estrutura organizada separando frontend, backend, hardware e documentação:

```
monitoramento-iot-TCC/
├── app/                    # Next.js App Router
│   ├── api/                # Rotas da API
│   └── page.tsx            # Página principal
├── components/             # Componentes React
├── contexts/               # Contextos React (lab-context)
├── hooks/                  # Hooks personalizados (use-alert-system)
├── lib/                    # Utilitários (db-store, utils)
└── codigo-ESP/             # Firmware ESP32
```

O frontend utiliza Next.js 14 com App Router, gerenciando estado através de React Context API e hooks personalizados. O backend é implementado como rotas da API do Next.js, com a classe `PostgresDataStore` centralizando operações de banco de dados.

Convenções: TypeScript em todo código, componentes em PascalCase, funções em camelCase, comentários em português.

---

## Hardware e Sensores

### Microcontrolador ESP32

O ESP32 DevKit V1 foi escolhido por sua conectividade Wi-Fi nativa, dois núcleos de processamento e custo acessível. Possui 34 pinos GPIO com vários analógicos (ADC) para leitura do sensor LDR. Durante desenvolvimento, foi necessário considerar interferência eletromagnética do Wi-Fi, resolvida com filtros de hardware.

### Sensor DHT11

Escolhido após análise comparativa com DHT22. Embora menos preciso (2°C vs 0.5°C), é suficiente para detectar mudança de estado (ar ligado/desligado). A diferença térmica entre ambiente climatizado (20-23°C) e não climatizado (26-28°C) é detectável mesmo com menor resolução. Opera na faixa de 0-50°C, adequado para ambientes internos.

### Sensor LDR

Utiliza LDR conectado via divisor de tensão ao ADC do ESP32. Valores variam de 0 (escuro) a 4095 (claro). Durante testes, identificou-se que iluminação natural abundante pode gerar valores elevados mesmo com luzes desligadas, evidenciando importância da configuração de limites na interface.

### Sensor PIR HC-SR501

Detecta movimento através de radiação infravermelha. Potenciômetros ajustados para máxima sensibilidade e menor tempo de retenção, com controle temporal feito no software. Interferência do Wi-Fi foi resolvida com capacitores de filtro e refinamento do firmware.

### Alimentação

Sistema alimentado via USB 5V (mínimo 1A). Consumo: picos de 240mA durante Wi-Fi, ~80mA em idle. Para instalações permanentes, recomenda-se capacitor 1000µF na alimentação e fonte dedicada.

---

## API e Endpoints

A API segue padrões REST utilizando Next.js API Routes. Documentação completa disponível em `/api/docs` (Swagger/OpenAPI).

### Principais Endpoints

**POST /api/gravar**: Recebe dados do ESP32, valida (temperatura -40 a 100°C, umidade 0-100%, luminosidade 0-4095) e armazena no PostgreSQL. Implementa limpeza automática mantendo últimas 1000 entradas.

**GET /api/atual**: Retorna registro mais recente dos sensores. Consultado a cada 3 segundos pelo frontend. Implementa cache-busting agressivo através de parâmetros de query e headers HTTP.

**GET /api/historico**: Retorna registros históricos para gráficos (padrão 100, configurável via `limit`). Dados otimizados incluindo apenas temperatura, luminosidade e timestamp.

**GET /api/system-status**: Fornece saúde do sistema (banco, ESP32, API). Classifica ESP32 como "connected" (≤7s), "stale" (7-17s) ou "disconnected" (>17s) baseado no tempo desde última transmissão.

Documentação interativa disponível em `/docs` com Swagger UI.

---

## Frontend e Componentes

O frontend utiliza Next.js 14, React 18, TypeScript, TailwindCSS e Radix UI. A aplicação segue arquitetura de componentes hierárquica, com `page.tsx` como orquestrador principal renderizando views condicionalmente baseado na seleção do usuário.

### Sistema de Laboratórios

Implementado via `LabContext`, gerencia estado global do laboratório selecionado. Primeira visita exibe `LabSelector` com cards. Seleção persiste no `localStorage`. Laboratórios inativos exibem `NoDataView` informativa.

### Dashboard Principal

`DashboardView` apresenta cards com métricas atuais (temperatura, umidade, luminosidade, movimento), gráficos históricos interativos (Recharts) e log de eventos recentes.

### Visualização de Sensores

`SensorsView` apresenta informações detalhadas de cada sensor, útil para diagnóstico e calibração. `HistoryView` exibe gráficos temporais para análise de tendências e padrões de uso.

---

## Banco de Dados

O sistema utiliza PostgreSQL aproveitando tipos de dados precisos, transações ACID e capacidades avançadas de consulta. A tabela principal `sensor_data` armazena todas as leituras com ID serial, valores dos sensores, campos de alerta e timestamps.

O campo `timestamp` utiliza `TIMESTAMP WITH TIME ZONE` para garantir correção independente de fuso horário. O campo `esp32_timestamp` armazena timestamp original do ESP32 em milissegundos, útil para sincronização e detecção de perda de dados.

Índices em `timestamp DESC` e `id DESC` otimizam consultas frequentes. O sistema mantém tempos de resposta abaixo de 50ms mesmo com mais de 10.000 registros.

Limpeza automática mantém apenas últimos 1000 registros, executada periodicamente a cada 100 inserções. Para produção, recomenda-se configurar backups regulares (Neon oferece backups automáticos).

---

## Sistema de Alertas

O sistema implementa lógica temporal que cruza dados de múltiplos sensores para identificar desperdício energético.

### Lógica de Detecção

Opera em três etapas: (1) monitora movimento via PIR, atualizando timestamp e limpando alertas quando movimento detectado; (2) calcula tempo sem movimento a cada 3 segundos; (3) com ausência confirmada além do limiar configurado, verifica condições dos demais sensores e gera alertas.

### Configuração de Parâmetros

Todos os parâmetros são configuráveis via interface web:
- **Tempo sem movimento**: 5-15 minutos típicos
- **Limite de temperatura**: 20-24°C típicos
- **Limite de luminosidade**: Calibrado por ambiente

A configurabilidade foi essencial durante testes, quando iluminação natural gerava falsos positivos. Ajuste do limite de luminosidade resolveu o problema sem modificar código.

### Tipos de Alertas

**Ar Condicionado** (crítico): Temperatura abaixo do limite + sem movimento. **Iluminação** (aviso): Luminosidade acima do limite + sem movimento. Apenas um alerta de cada tipo é mantido ativo. Interface exibe estatísticas e permite limpeza manual. Histórico mantém últimos 20 alertas, removendo automaticamente após 24 horas.

---

## Desenvolvimento e Contribuição

O código está disponível publicamente para uso, estudo e contribuições. Recomenda-se Visual Studio Code com extensões para TypeScript, React e TailwindCSS.

O projeto utiliza ESLint e TypeScript. Execute `pnpm lint` e `pnpm type-check` antes de commits.

### Convenções de Commit

- `feat:` novas funcionalidades
- `fix:` correções de bugs
- `docs:` documentação
- `refactor:` refatoração
- `test:` testes

### Processo de Contribuição

1. Fork do repositório
2. Crie branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit seguindo convenções
4. Push e abra Pull Request

Recomenda-se adicionar testes para novas funcionalidades, especialmente para lógica crítica como sistema de alertas.

---

## Troubleshooting

### ESP32 não conecta ao Wi-Fi

Verifique credenciais (SSID/senha), sinal Wi-Fi, configurações de firewall/MAC filtering e utilize fonte dedicada.

### Sensor PIR gera falsos positivos

Adicione capacitores de filtro (100µF e 0.1µF) na alimentação, ajuste potenciômetro de sensibilidade, reposicione sensor para evitar fontes de calor estáticas.

### Alertas falsos de luminosidade

Ajuste limite de luminosidade na interface, reposicione sensor LDR para não receber luz solar direta, realize calibração em diferentes horários.

### Dados não aparecem no dashboard

Verifique Serial Monitor do ESP32, URL do servidor, conectividade de rede, inserção no banco via `/api/gravar` e limpe cache do navegador.

### Performance degradada

Execute limpeza via `/api/cleanup`, verifique índices no banco, otimize queries e configure pool de conexões adequadamente.

---

## Roadmap e Melhorias Futuras

### Curto Prazo

Instalação permanente nos laboratórios do Bloco E, calibração fina de sensores em campo e expansão para outros laboratórios após validação.

### Médio Prazo

Notificações automáticas (email/app), relatórios periódicos automáticos, dashboard administrativo consolidado e integração com sistemas de gestão predial.

### Longo Prazo

Machine Learning para previsão de padrões, análise preditiva, expansão para outros blocos e automação de ações corretivas.

### Melhorias Técnicas

Suite de testes automatizados, monitoramento de performance, documentação expandida e otimizações avançadas de banco de dados.

---

## Conclusão

Esta wiki documenta o sistema de monitoramento IoT para ambientes acadêmicos, cobrindo aspectos técnicos, instalação, desenvolvimento e uso. O sistema demonstra viabilidade de soluções de baixo custo para eficiência energética em instituições de ensino.

A arquitetura com separação clara entre hardware, backend e frontend facilita manutenção e expansão. A flexibilidade configuracional garante adaptação a diferentes ambientes sem modificações estruturais.

O código-fonte completo e esta documentação estão disponíveis publicamente para uso, estudo e contribuições. Para questões ou contribuições, consulte o repositório GitHub do projeto.



