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

### Evolução da População

```python
def evoluir_geracao(self):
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
```

Este método implementa um ciclo completo de evolução:
1. Avalia cada indivíduo na população atual
2. Rastreia o melhor indivíduo encontrado
3. Implementa "elitismo"

pythonCopydef run_evolution(self, generations=50):
    # Executa o algoritmo genético por várias gerações

Inicializa a população.
Evolui a população pelo número especificado de gerações.
Rastreia e relata as melhores pontuações ao longo do tempo.

3. Funções de Visualização
pythonCopydef visualize_evolution(self, scores):
    # Plota a evolução das melhores pontuações ao longo das gerações

Cria um gráfico mostrando como a melhor pontuação melhora com cada geração.

pythonCopydef visualize_best_linkage(self):
    # Visualiza o mecanismo com as melhores proporções encontradas

Cria uma animação do mecanismo otimizado em ação.
Mostra o caminho percorrido pelo pé e as posições das juntas em tempo real.

4. Código Principal
pythonCopyif __name__ == "__main__":
    # Executa o processo de otimização e visualiza os resultados

Cria um otimizador genético com população de 100 indivíduos e taxa de mutação de 10%.
Executa a evolução por 20 gerações.
Visualiza o processo de evolução e o mecanismo otimizado.
Compara o resultado com o design original de Jansen.

O processo se assemelha ao de Jansen porque:

Abordagem evolutiva: Assim como Jansen, o código usa princípios evolutivos para otimizar o mecanismo.
Critérios similares: Jansen buscava um caminho plano para o pé quando está no chão, que é o principal critério de avaliação no código.
Espaço de busca: As limitações dos comprimentos das hastes são semelhantes às restrições físicas que Jansen enfrentava com tubos de PVC.

A principal diferença é que Jansen provavelmente usou um modelo físico mais detalhado que considerava fatores como atrito, inércia e estabilidade com múltiplas pernas, enquanto esta simulação é mais simplificada.
Este código demonstra o poder dos algoritmos genéticos para otimização de design - partindo de configurações aleatórias, ele encontra soluções que se aproximam ou potencialmente superam o design manual humano, assim como Jansen descobriu suas proporções ideais através de um processo evolutivo computacional.