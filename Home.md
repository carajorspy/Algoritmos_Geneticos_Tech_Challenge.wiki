Welcome to the Algoritmos_Geneticos_Tech_Challenge wiki!


# Explicação Detalhada do Simulador e Otimizador do Mecanismo de Jansen

## 1. Introdução ao Mecanismo de Jansen

O código implementa um simulador e otimizador para o "Strandbeest" de Theo Jansen, que é um mecanismo mecânico famoso que simula movimentos de caminhada usando apenas entradas rotacionais. O projeto utiliza algoritmos genéticos para encontrar configurações mais eficientes do que o design original.

## 2. Classe SimuladorMecanismo

### Inicialização e Parâmetros Base

```python
def __init__(self, comprimentos_links=None):
    # Usa os comprimentos ótimos de Jansen como padrão se nenhum for fornecido
    if comprimentos_links is None:
        self.comprimentos_links = {
            'a': 38,    # Comprimento da manivela
            'b': 41.5,  # Conexão da manivela
            'c': 39.3,  # Lado do triângulo
            # ... outros comprimentos
        }
    else:
        self.comprimentos_links = comprimentos_links
```

Nesta parte, o código estabelece os comprimentos padrão para cada componente do mecanismo. Cada letra (a-k) representa um link diferente do mecanismo de Jansen, com os valores padrão baseados no design original. O construtor aceita comprimentos personalizados, facilitando a implementação da otimização genética.

### Cálculo da Cinemática do Mecanismo

```python
def resolver_mecanismo(self, angulo_manivela):
    # Converte graus para radianos
    theta = np.radians(angulo_manivela)
    
    # Calcula a posição final da manivela (ponto 2)
    p2 = self.ponto_fixo1 + np.array([a * np.cos(theta), a * np.sin(theta)])
    
    # Cálculo aproximado para o ponto 3
    angulo_bc = theta + np.pi/6  # Esta é uma simplificação
    p3 = p2 + np.array([b * np.cos(angulo_bc), b * np.sin(angulo_bc)])
```

Esta é a parte central do simulador, onde a cinemática do mecanismo é calculada. Para cada ângulo da manivela, o código:
1. Converte o ângulo de graus para radianos
2. Calcula a posição do ponto 2 (fim da manivela) usando equações trigonométricas
3. Calcula aproximadamente outros pontos do mecanismo
4. Determina a posição final do "pé" (ponto de contato com o chão)

A implementação usa simplificações, pois um cálculo completo da cinemática envolveria resolver sistemas de equações não-lineares (interseções de círculos).

### Avaliação da Qualidade do Mecanismo

```python
def avaliar_caminho_pe(self):
    # Obtém o caminho do pé
    caminho_pe = self.simular_rotacao_completa()
    
    # Encontra pontos na metade inferior do caminho
    valores_y = caminho_pe[:, 1]
    mediana_y = np.median(valores_y)
    pontos_inferiores = caminho_pe[valores_y < mediana_y]
    
    # Calcula a variância dos valores y na parte inferior
    pontuacao_planicidade = np.var(pontos_inferiores[:, 1]) * 10
    
    # Calcula o comprimento total do caminho
    comprimento_caminho = 0
    for i in range(len(caminho_pe) - 1):
        comprimento_caminho += np.linalg.norm(caminho_pe[i+1] - caminho_pe[i])
    
    # Combina métricas (menor é melhor)
    pontuacao = pontuacao_planicidade + comprimento_caminho * 0.01
```

Esta função é crucial para o processo de otimização, pois define a "aptidão" de cada design. A avaliação foca em duas métricas principais:

1. **Planicidade**: Quão plana é a parte inferior do caminho - calculada como a variância dos valores Y na metade inferior do caminho. Um caminho plano na parte inferior permite um contato mais consistente com o solo.

2. **Eficiência de movimento**: Calculada como o comprimento total do caminho. Um caminho mais curto é considerado mais eficiente por exigir menos movimento.

A pontuação final combina essas métricas com pesos diferentes, onde valores menores indicam melhores designs.

## 3. Classe OtimizadorGenetico

### Configuração do Algoritmo Genético

```python
def __init__(self, tamanho_populacao=50, taxa_mutacao=0.1):
    self.tamanho_populacao = tamanho_populacao
    self.taxa_mutacao = taxa_mutacao
    self.populacao = []
    self.melhor_individuo = None
    self.melhor_pontuacao = float('inf')
    
    # Limites de intervalo para cada link (min, max)
    self.intervalos_links = {
        'a': (20, 60),    # Comprimento da manivela
        # ... outros limites
    }
```

Esta parte configura os parâmetros do algoritmo genético:
- `tamanho_populacao`: Quantos designs diferentes serão avaliados em cada geração
- `taxa_mutacao`: Probabilidade de um gene (comprimento de link) sofrer uma mutação
- `intervalos_links`: Define os limites mínimos e máximos para cada link, restringindo o espaço de busca

### Operações Genéticas

```python
def cruzamento(self, pai1, pai2):
    """Cria filho combinando os genes dos pais."""
    filho = {}
    for link in self.intervalos_links.keys():
        # 50% de chance de herdar de cada pai
        if random.random() < 0.5:
            filho[link] = pai1[link]
        else:
            filho[link] = pai2[link]
    return filho

def mutar(self, individuo):
    """Muta genes aleatoriamente com probabilidade taxa_mutacao."""
    mutado = individuo.copy()
    for link, (val_min, val_max) in self.intervalos_links.items():
        if random.random() < self.taxa_mutacao:
            # Perturba o valor dentro de um intervalo
            delta = (val_max - val_min) * 0.1  # Permite 10% de mudança
            mutado[link] += random.uniform(-delta, delta)
            # Garante que esteja dentro dos limites
            mutado[link] = max(val_min, min(val_max, mutado[link]))
    return mutado
```

Estas funções implementam dois operadores genéticos fundamentais:

1. **Cruzamento (Crossover)**: Combina características de dois "pais" para criar um "filho", escolhendo aleatoriamente de qual pai herdar cada comprimento de link.

2. **Mutação**: Introduz variações aleatórias nos comprimentos dos links, com uma probabilidade definida pela `taxa_mutacao`. A mutação é importante para explorar novas áreas do espaço de busca que o cruzamento sozinho não alcançaria.

### Seleção de Indivíduos

```python
def selecionar_pais(self, pontuacoes_aptidao):
    # Converte pontuações para probabilidades de seleção (pontuação menor = probabilidade maior)
    pontuacao_max = max(pontuacoes_aptidao) + 1  # Adiciona 1 para evitar divisão por zero
    probs_selecao = [(pontuacao_max - pontuacao) / pontuacao_max for pontuacao in pontuacoes_aptidao]
    
    # Normaliza probabilidades
    total = sum(probs_selecao)
    if total == 0:  # Se todos os indivíduos tiverem a mesma pontuação
        probs_selecao = [1/len(pontuacoes_aptidao)] * len(pontuacoes_aptidao)
    else:
        probs_selecao = [p / total for p in probs_selecao]
    
    # Seleciona dois pais
    indices_pais = np.random.choice(
        range(len(self.populacao)), 
        size=2, 
        p=probs_selecao, 
        replace=False
    )
    return [self.populacao[i] for i in indices_pais]
```

Esta função implementa a seleção proporcional à aptidão, onde:
1. Os indivíduos com melhor aptidão (pontuação menor) têm maior probabilidade de serem escolhidos
2. As pontuações são convertidas em probabilidades, sendo normalizadas para somarem 1
3. Dois indivíduos são selecionados aleatoriamente conforme essas probabilidades

Vou explicar em detalhes a função `evoluir_geracao` e as partes relacionadas do código de otimização genética para o mecanismo Strandbeest.

A função `evoluir_geracao` é o coração do algoritmo genético implementado na classe `OtimizadorGenetico`. Ela é responsável por avançar a população de soluções candidatas (possíveis designs de mecanismos Strandbeest) de uma geração para a próxima.

Vamos analisar a função passo a passo:

```python
def evoluir_geracao(self):
    """Evolui uma geração da população."""
    # Avalia aptidão para todos os indivíduos
    pontuacoes_aptidao = [self.avaliar_individuo(ind) for ind in self.populacao]
    
    # Rastreia o melhor indivíduo
    idx_pontuacao_min = np.argmin(pontuacoes_aptidao)
    if pontuacoes_aptidao[idx_pontuacao_min] < self.melhor_pontuacao:
        self.melhor_pontuacao = pontuacoes_aptidao[idx_pontuacao_min]
        self.melhor_individuo = self.populacao[idx_pontuacao_min].copy()
    
    # Cria nova geração
    nova_populacao = []
    
    # Elitismo: mantém o melhor indivíduo
    nova_populacao.append(self.populacao[idx_pontuacao_min].copy())
    
    # Cria o resto da população
    while len(nova_populacao) < self.tamanho_populacao:
        # Seleciona pais
        pais = self.selecionar_pais(pontuacoes_aptidao)
        
        # Cria filho
        filho = self.cruzamento(pais[0], pais[1])
        
        # Muta
        filho = self.mutar(filho)
        
        # Adiciona à nova população
        nova_populacao.append(filho)
    
    self.populacao = nova_populacao
    
    return self.melhor_pontuacao
```

### 1. Avaliação de aptidão

Primeiro, o algoritmo avalia a "aptidão" (fitness) de cada indivíduo na população atual:

```python
pontuacoes_aptidao = [self.avaliar_individuo(ind) for ind in self.populacao]
```

A função `avaliar_individuo` chama o simulador para testar cada possível design do mecanismo, calculando uma pontuação que mede quão bem o mecanismo funciona. Neste caso, **pontuações menores são melhores**, pois representam um caminho do pé mais eficiente para o Strandbeest.

A função de avaliação é implementada assim:

```python
def avaliar_individuo(self, individuo):
    """Avalia a aptidão de um indivíduo (menor é melhor)."""
    simulador = SimuladorMecanismo(individuo)
    try:
        pontuacao = simulador.avaliar_caminho_pe()
        return pontuacao
    except:
        # Se a simulação falhar (ex: impossibilidade mecânica)
        return float('inf')
```

### 2. Rastreamento do melhor indivíduo

O algoritmo identifica o indivíduo com a pontuação mais baixa (melhor) e o armazena como o melhor indivíduo encontrado até agora:

```python
idx_pontuacao_min = np.argmin(pontuacoes_aptidao)
if pontuacoes_aptidao[idx_pontuacao_min] < self.melhor_pontuacao:
    self.melhor_pontuacao = pontuacoes_aptidao[idx_pontuacao_min]
    self.melhor_individuo = self.populacao[idx_pontuacao_min].copy()
```

### 3. Elitismo

O algoritmo usa uma estratégia chamada "elitismo", garantindo que o melhor indivíduo desta geração sobreviva para a próxima geração:

```python
nova_populacao = []
nova_populacao.append(self.populacao[idx_pontuacao_min].copy())
```

### 4. Criação da nova geração

O restante da nova população é criado através de seleção, cruzamento e mutação:

```python
while len(nova_populacao) < self.tamanho_populacao:
    # Seleciona pais
    pais = self.selecionar_pais(pontuacoes_aptidao)
    
    # Cria filho
    filho = self.cruzamento(pais[0], pais[1])
    
    # Muta
    filho = self.mutar(filho)
    
    # Adiciona à nova população
    nova_populacao.append(filho)
```

Vamos analisar cada etapa:

#### a) Seleção de pais

A função `selecionar_pais` seleciona dois indivíduos para reprodução, com maior probabilidade de escolher indivíduos com melhor desempenho (menor pontuação):

```python
def selecionar_pais(self, pontuacoes_aptidao):
    """Seleciona pais com probabilidade inversamente proporcional à aptidão."""
    # Converte pontuações para probabilidades de seleção (pontuação menor = probabilidade maior)
    pontuacao_max = max(pontuacoes_aptidao) + 1  # Adiciona 1 para evitar divisão por zero
    probs_selecao = [(pontuacao_max - pontuacao) / pontuacao_max for pontuacao in pontuacoes_aptidao]
    
    # Normaliza probabilidades
    total = sum(probs_selecao)
    if total == 0:  # Se todos os indivíduos tiverem a mesma pontuação
        probs_selecao = [1/len(pontuacoes_aptidao)] * len(pontuacoes_aptidao)
    else:
        probs_selecao = [p / total for p in probs_selecao]
    
    # Seleciona dois pais
    indices_pais = np.random.choice(
        range(len(self.populacao)), 
        size=2, 
        p=probs_selecao, 
        replace=False
    )
    return [self.populacao[i] for i in indices_pais]
```

Esta função faz o seguinte:
- Inverte as pontuações para que indivíduos com pontuações mais baixas (melhores) recebam probabilidades de seleção mais altas
- Normaliza as probabilidades para que somem 1
- Usa `np.random.choice` para selecionar dois indivíduos baseado nessas probabilidades

#### b) Cruzamento (crossover)

A função `cruzamento` combina as características dos dois pais para criar um filho:

```python
def cruzamento(self, pai1, pai2):
    """Cria filho combinando os genes dos pais."""
    filho = {}
    for link in self.intervalos_links.keys():
        # 50% de chance de herdar de cada pai
        if random.random() < 0.5:
            filho[link] = pai1[link]
        else:
            filho[link] = pai2[link]
    return filho
```

Para cada comprimento de link (a, b, c, etc.), o filho tem 50% de chance de herdar o valor do pai1 ou do pai2.

#### c) Mutação

A função `mutar` introduz pequenas alterações aleatórias nos genes do filho:

```python
def mutar(self, individuo):
    """Muta genes aleatoriamente com probabilidade taxa_mutacao."""
    mutado = individuo.copy()
    for link, (val_min, val_max) in self.intervalos_links.items():
        if random.random() < self.taxa_mutacao:
            # Perturba o valor dentro de um intervalo
            delta = (val_max - val_min) * 0.1  # Permite 10% de mudança
            mutado[link] += random.uniform(-delta, delta)
            # Garante que esteja dentro dos limites
            mutado[link] = max(val_min, min(val_max, mutado[link]))
    return mutado
```

Para cada comprimento de link, há uma probabilidade `taxa_mutacao` (geralmente 10%) de que o valor seja alterado aleatoriamente em ±10% da faixa permitida.

### 5. Substituição da população

Finalmente, a nova população substitui a antiga:

```python
self.populacao = nova_populacao
return self.melhor_pontuacao
```

### Fluxo completo do algoritmo genético

A função `executar_evolucao` executa todo o processo de otimização por um número especificado de gerações:

```python
def executar_evolucao(self, geracoes=50):
    """Executa o algoritmo genético por múltiplas gerações."""
    self.inicializar_populacao()
    
    melhores_pontuacoes = []
    
    for ger in range(geracoes):
        melhor_pontuacao = self.evoluir_geracao()
        melhores_pontuacoes.append(melhor_pontuacao)
        
        print(f"Geração {ger+1}/{geracoes}: Melhor Pontuação = {melhor_pontuacao:.4f}")
    
    print("\nEvolução completa!")
    print(f"Melhores proporções de mecanismo encontradas:")
    for link, valor in self.melhor_individuo.items():
        print(f"{link}: {valor:.2f}")
        
    return melhores_pontuacoes, self.melhor_individuo
```
4. Código Principal
pythonCopyif __name__ == "__main__":
    # Executa o processo de otimização e visualiza os resultados

Cria um otimizador genético com população de 100 indivíduos e taxa de mutação de 10%.
Executa a evolução por 20 gerações.
Visualiza o processo de evolução e o mecanismo otimizado.
Compara o resultado com o design original de Jansen.

O processo começa com uma população aleatória gerada por `inicializar_populacao()`, depois executa `evoluir_geracao()` repetidamente, rastreando as melhores pontuações ao longo do tempo.

### Resumo do algoritmo genético

Em resumo, o algoritmo genético usado para otimizar o mecanismo Strandbeest funciona assim:

1. **Inicialização**: Cria uma população inicial de possíveis designs de mecanismos com comprimentos de links aleatórios
2. **Avaliação**: Testa cada design na simulação e atribui uma pontuação baseada na qualidade do movimento do pé
3. **Seleção**: Seleciona indivíduos para reprodução, favorecendo os que têm melhor desempenho
4. **Cruzamento**: Combina as características de dois pais para criar novos designs
5. **Mutação**: Introduz pequenas variações aleatórias para explorar novas possibilidades
6. **Elitismo**: Garante que o melhor indivíduo de cada geração sobreviva para a próxima
7. **Repetição**: Repete o processo por várias gerações, melhorando gradualmente os designs

Este processo imita a evolução natural para encontrar proporções de links que criam um movimento de pé mais eficiente para o mecanismo Strandbeest.

O processo se assemelha ao de Jansen porque:

Abordagem evolutiva: Assim como Jansen, o código usa princípios evolutivos para otimizar o mecanismo.
Critérios similares: Jansen buscava um caminho plano para o pé quando está no chão, que é o principal critério de avaliação no código.
Espaço de busca: As limitações dos comprimentos das hastes são semelhantes às restrições físicas que Jansen enfrentava com tubos de PVC.

A principal diferença é que Jansen provavelmente usou um modelo físico mais detalhado que considerava fatores como atrito, inércia e estabilidade com múltiplas pernas, enquanto esta simulação é mais simplificada.
Este código demonstra o poder dos algoritmos genéticos para otimização de design - partindo de configurações aleatórias, ele encontra soluções que se aproximam ou potencialmente superam o design manual humano, assim como Jansen descobriu suas proporções ideais através de um processo evolutivo computacional.