# C++ Standard Template Library (STL)

## Aula relacionada recomendada

<figure markdown="span" class="left-caption">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/beHruxE8D0M?si=gQICcS7_hceNuraj" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption>Cŕeditos: Canal Maratona UFMG.</figcaption>
</figure>

## Conhecendo a STL
A **Standard Template Library** (STL) do C++ é um conjunto de classes e funções baseadas em templates que implementam estruturas de dados e algoritmos amplamente utilizados, como listas, pilhas, vetores, ordenação, busca, entre outros.

Nesta seção, vamos conhecer as principais estruturas e algoritmos da STL que são usados na programação competitiva.

## Template básico para a prática desta seção

Para facilitar nossa prática nessa seção utilizaremos esse template simples para praticar as estruturas:

```cpp title="template.cpp" linenums="1"
#include <bits/stdc++.h>
using namespace std;

int main() {

  return 0;
}
```

### `#!cpp #include <bits/stdc++.h>`
É um arquivo de cabeçalho que já inclui todas as bibliotecas padrão, ou seja, você não precisa dar `#!cpp #include` manualmente para cada estrutura de dados ou algoritmo que for usar. Por exemplo, se precisar de `vector` e `set`, normalmente teria que incluir `#!cpp #include <vector>` e `#!cpp #include <set>` separadamente. Com `#!cpp #include <bits/stdc++.h>`, tudo isso já vem junto, facilitando o uso e economizando tempo.

### `#!cpp using namespace std;`
O `#!cpp using namespace std;` é uma diretiva no C++ que permite que você use os elementos da biblioteca padrão (std) sem precisar escrever `#!cpp std::` antes de cada um deles. Isso facilita a escrita do código, pois você não precisa digitar `#!cpp std::` repetidamente para acessar coisas como `#!cpp cout`, `#!cpp cin`, `#!cpp vector`, entre outros.

Por exemplo, se você não usar o `#!cpp using namespace std;`, seria necessário escrever `#!cpp std::cout`, `#!cpp std::cin`, `#!cpp std::vector`, etc. Com o `#!cpp using namespace std;`, basta escrever `#!cpp cout`, `#!cpp cin`, `#!cpp vector`, e o compilador entenderá automaticamente que você está se referindo à versão padrão dessas funções e estruturas.

## Estruturas de Dados
Na linguagem C++, várias estruturas de dados que são vistas nas disciplinas iniciais da graduação já estão implementadas. Nessa seção vamos estar mostrando como elas são declaradas e algumas funções que elas tem.

Nas estruturas de dados que aqui serão passadas e em todas as outras que existem dentro da STL, existem algumas funções que são em comum com todas elas. Vamos estar falando um pouco delas aqui no começo dessa seção:

### Funções em comum

Aqui vamos falar de algumas funções que acabam aparecendo na maioria das estruturas de dados que temos na STL que são relevantes em competições de programação. Elas fazem a mesma coisa em todas as estruturas onde existem e tem a mesma complexidade nelas também. As únicas exceções são $\texttt{stack}$, $\texttt{queue}$ e $\texttt{priority_queue}$, que só possuem $\texttt{size}$ e $\texttt{empty}$ dentre as funções abaixo, já que nelas só se acessa as extremidades da estrutura.

+ $\texttt{size}$: Função que retorna a quantidade de elementos na estrutura em complexidade constante $\mathcal{O}(1)$.
+ $\texttt{empty}$: Retorna $0$ se há algum elemento na estrutura. Retorna $1$ caso contrário. Complexidade $\mathcal{O}(1)$.
+ $\texttt{clear}$: Remove todos os elementos da estrutura. Complexidade $\mathcal{O}(N)$, onde $N$ é a quantidade de elementos. Não existe em $\texttt{stack}$, $\texttt{queue}$ e $\texttt{priority_queue}$.
+ $\texttt{begin}$ / $\texttt{end}$: Retornam o iterador para o primeiro elemento e o iterador para a posição logo após o último, respectivamente. São usados em algoritmos como $\texttt{sort}$ e $\texttt{reverse}$. Complexidade constante $\mathcal{O}(1)$. Não existem em $\texttt{stack}$, $\texttt{queue}$ e $\texttt{priority_queue}$, pois nelas só se acessa as extremidades.

### Vector

**Declaração:** `#!cpp vector<T> v;` onde $T$ é o tipo dos elementos da estrutura.

Mantém um array dinâmico. Para matrizes, pode-se usar um vector de vector para as linhas, e um vector com tipo dos elementos para as colunas.

**Funções básicas:**

+ $\texttt{push_back}$: Adiciona o elemento ao final do vector em complexidade constante;
+ $\texttt{pop_back}$: Remove o elemento na última posição do vector em complexidade constante.
+ $\texttt{operator[]}$: Acessa o elemento na posição desejada em complexidade constante.

**Exemplo:**

```cpp title="vector.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	vector<int> vec; // cria um vector de inteiros, inicialmente vazio.

	vec.push_back(3); // insere 3 no final do vector. vec = {3}
	vec.push_back(5); // insere 5 no final do vector. vec = {3, 5}
	vec.pop_back(); // remove o ultimo elemento inserido no vector (o 5). vec = {3}
	vec.push_back(9); // insere 9 no final do vector. vec = {3, 9}

	cout << vec.size() << endl; // imprime o tamanho do vector, nesse caso o valor 2.
	cout << vec[1] << endl; // acessa o elemento na posição 1 (a contagem começa em 0), imprime o valor 9.
	for(int x: vec) cout << x << " "; // percorre e imprime todos os elementos do vector: 3 9
	cout << endl;

	vector<vector<int>> mat(2, vector<int>(3, 0)); // matriz 2x3 (2 linhas e 3 colunas) preenchida com zeros.
	mat[1][2] = 7; // altera o elemento da linha 1, coluna 2.

	return 0;
}
```

### String

**Declaração:** `#!cpp string s;`

Mantém uma sequência de caracteres. Por dentro, ela funciona de forma muito parecida com um `#!cpp vector<char>`, mas com várias funções extras para trabalhar com texto, como concatenar, procurar e cortar pedaços.

Para ler uma palavra (até o próximo espaço ou quebra de linha) usamos `#!cpp cin >> s;`. Para ler uma linha inteira, incluindo os espaços, usamos `#!cpp getline(cin, s);`.

**Funções Básicas:**

+ $\texttt{size}$ / $\texttt{length}$: Retorna a quantidade de caracteres da string. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{push_back}$ / $\texttt{pop_back}$: Adiciona/remove um caractere no final da string. Complexidade constante $\mathcal{O}(1)$.
+ operador $\texttt{[]}$: Acessa o caractere na posição desejada. Complexidade constante $\mathcal{O}(1)$.
+ operador $\texttt{+}$ / $\texttt{+=}$: Concatena duas strings. Complexidade $\mathcal{O}(N)$, onde $N$ é o tamanho da string que está sendo adicionada.
+ $\texttt{substr(pos, len)}$: Retorna a substring que começa na posição $\texttt{pos}$ e tem tamanho $\texttt{len}$. Complexidade $\mathcal{O}(len)$.
+ $\texttt{find}$: Procura um caractere ou uma string dentro da string e retorna a posição da primeira ocorrência. Se não encontrar, retorna $\texttt{string::npos}$. Complexidade $\mathcal{O}(N \cdot M)$ no pior caso, onde $N$ é o tamanho da string e $M$ o tamanho do que está sendo procurado.
+ Operadores $\texttt{<, >, ==}$: Comparam duas strings em ordem lexicográfica (a ordem do dicionário). Complexidade $\mathcal{O}(N)$.

Também existem as funções $\texttt{to_string}$, que converte um número em string, e $\texttt{stoi}$, que converte uma string em um inteiro.

**Exemplo:**

```cpp title="string.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	string s = "maratona"; // cria uma string já com um valor.

	cout << s.size() << endl; // imprime o tamanho da string, nesse caso o valor 8.

	s.push_back('!'); // adiciona o caractere '!' no final. s = "maratona!"
	s.pop_back(); // remove o último caractere. s = "maratona"
	s += " ufg"; // concatena outra string no final. s = "maratona ufg"

	cout << s[0] << endl; // imprime o primeiro caractere, 'm'.
	s[0] = 'M'; // altera o primeiro caractere. s = "Maratona ufg"

	cout << s.substr(0, 4) << endl; // imprime 4 caracteres a partir da posição 0: "Mara".

	cout << s.find("ufg") << endl; // imprime a posição onde "ufg" começa, nesse caso o valor 9.
	if(s.find("xyz") == string::npos) cout << "xyz nao encontrado" << endl; // imprime "xyz nao encontrado".

	string a = "abc", b = "abd";
	if(a < b) cout << "abc vem antes de abd" << endl; // comparação lexicográfica, imprime a frase.

	int n = stoi("123"); // converte a string "123" para o inteiro 123.
	string t = to_string(n + 1); // converte o inteiro 124 para a string "124".
	cout << t << endl; // imprime "124".

	return 0;
}
```

### Pair

**Declaração:** `#!cpp pair<T1,T2> p;`, onde $T1$ e $T2$ são os tipos dos elementos.

É uma estrutura simples que agrupa dois valores em uma única variável, e os valores podem ser de tipos diferentes. É muito utilizada, por exemplo, para guardar coordenadas ($x,y$) de um plano cartesiano, arestas com peso em grafos ou ordenar dados compostos.

**Funções Básicas:**

+ $\texttt{p.first}$: Acessa ou modifica o primeiro elemento do par. Complexidade constante $\mathcal{O}(1)$;
+ $\texttt{p.second}$: Acessa ou modifica o segundo elemento do par. Complexidade constante $\mathcal{O}(1)$;
+ $\texttt{make_pair(a,b)}$: Cria e retorna um par com os valores fornecidos. Complexidade constante $\mathcal{O}(1)$.

**Exemplo:**

```cpp title="pair.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	pair<int,string> x; // par onde o primeiro valor é um int e o segundo é uma string.
	x.first = 42; // atribui o primeiro valor do par.
	x.second = "Ola"; // atribui o segundo valor do par.

	cout << x.first << " " << x.second << endl; // imprime primeiro e segundo valores do par: 42 Ola

	vector<pair<int,int>> vec; // vector onde cada elemento é um par de inteiros.

	vec.push_back(make_pair(5, 10)); // insere o par (5,10) no vector.
	vec.push_back({3, 7}); // forma mais curta de inserir o par (3,7).

	sort(vec.begin(), vec.end()); // pares são ordenados pelo first e, em caso de empate, pelo second.
	cout << vec[0].first << " " << vec[0].second << endl; // imprime o par (3,7): 3 7

	return 0;
}
```

### Stack

**Declaração:** `#!cpp stack<T> s;`, onde $T$ é o tipo da variável da stack.

É uma estrutura do tipo LIFO (Last In, First Out) onde o último elemento inserido é o primeiro a sair da estrutura. Exemplos de uso dela são algoritmos de validação de parênteses, cálculo de expressões pós-fixada e também serve como a versão iterativa do algoritmo de Busca em Profundidade (DFS).

**Funções Básicas:**

+ $\texttt{push}$: Adiciona um elemento no topo da pilha. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{pop}$: Retira um elemento do topo da pilha. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{top}$: Acessa o elemento no topo da pilha sem removê-lo. Complexidade constante $\mathcal{O}(1)$.

**Exemplo:**

```cpp title="stack.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	stack<int> stk; // cria uma pilha de inteiros, inicialmente vazia.

	stk.push(45); // stk (da base para o topo) = 45
	stk.push(33); // stk = 45, 33
	stk.push(29); // stk = 45, 33, 29
	stk.pop(); // remove o topo (o último inserido, 29). stk = 45, 33

	cout << stk.top() << endl; // imprime o valor 33, que agora está no topo.
	cout << stk.size() << endl; // imprime o valor 2.

	return 0;
}
```

### Queue

**Declaração:** `#!cpp queue<T> q;`, onde $T$ é o tipo da variável da queue.

É uma estrutura do tipo FIFO (First In, First Out), onde o primeiro elemento adicionado à fila é o primeiro elemento a ser retirado dela, similar a uma fila de banco, onde o primeiro a chegar e se posicionar na fila é o primeiro a ser atendido. É a estrutura de dados fundamental para implementar algoritmos de Busca em Largura em Grafos e Matrizes (BFS).

**Funções Básicas:**

+ $\texttt{push}$: Adiciona um elemento no final da fila. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{pop}$: Retira um elemento do começo da fila. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{front}$: Acessa o elemento do começo da fila sem removê-lo. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{back}$: Acessa o último elemento colocado na fila. Complexidade constante $\mathcal{O}(1)$.

**Exemplo:**

```cpp title="queue.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	queue<int> q; // cria uma fila de inteiros, inicialmente vazia.

	q.push(20); // q (do começo para o final) = 20
	q.push(30); // q = 20, 30
	q.push(40); // q = 20, 30, 40
	q.pop(); // remove o começo da fila (o primeiro a entrar, 20). q = 30, 40
	q.push(55); // q = 30, 40, 55
	q.push(35); // q = 30, 40, 55, 35

	cout << q.front() << endl; // imprime o valor 30, que agora está no começo da fila.
	cout << q.back() << endl; // imprime o valor 35, o último a entrar na fila.

	return 0;
}
```

### Priority_Queue

**Declaração:** `#!cpp priority_queue<T> pq;`, onde $T$ é o tipo da variável da fila de prioridade.

Estrutura baseada internamente em um <a href="https://pt.wikipedia.org/wiki/Heap" target="_blank">Heap</a>. No $\texttt{C++}$, por padrão, o elemento de maior valor fica no topo da estrutura (Max Heap). Para que isso seja alterado, podemos usar a seguinte declaração: `#!cpp priority_queue<T, vector<T>, greater<T>> pq;`, assim invertendo a comparação dentro da estrutura, transformando-a em um Min Heap.

**Funções Básicas:**

+ $\texttt{push}$: Adiciona um elemento na estrutura e reorganiza o heap. Complexidade $\mathcal{O}(\log N)$.
+ $\texttt{pop}$: Retira um elemento de maior prioridade do heap e o reorganiza. Complexidade $\mathcal{O}(\log N)$.
+ $\texttt{top}$: Acessa o elemento no topo da fila sem removê-lo. Complexidade constante $\mathcal{O}(1)$

**Exemplo:**

```cpp title="priority_queue.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	priority_queue<int> pq; // Max Heap (maior elemento no topo)

	pq.push(10);
	pq.push(50);
	pq.push(30);

	cout << pq.top() << endl; // imprime o valor 50.
	pq.pop(); // remove o 50.
	cout << pq.top() << endl; // imprime o valor 30.

	priority_queue<int, vector<int>, greater<int>> mn; // Min Heap (menor elemento no topo)

	mn.push(10);
	mn.push(50);
	mn.push(30);

	cout << mn.top() << endl; // imprime o valor 10.

	return 0;
}
```

### Deque

**Declaração:** `#!cpp deque<T> d;`, onde $T$ é o tipo da variável da deque.

Um deque (double ended queue) é uma fila com dois fins. A ideia é você conseguir inserir no começo, inserir no final e ainda por cima ter acesso aleatório através do operador $\texttt{[]}$ igual no vector.

**Funções Básicas:**

+ $\texttt{push_front/push_back}$: Adiciona um elemento no começo/final do deque. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{pop_front/pop_back}$: Remove um elemento do começo/final do deque. Complexidade constante $\mathcal{O}(1)$.
+ operador $\texttt{[]}$: Acessa um elemento de uma posição específica. Complexidade constante $\mathcal{O}(1)$.
+ $\texttt{front/back}$: Retorna o primeiro/último elemento. Complexidade constante $\mathcal{O}(1)$.

**Exemplo:**

```cpp title="deque.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	deque<int> d;

	d.push_back(10); // d = {10}
	d.push_back(20); // d = {10, 20}
	d.push_front(5); // d = {5, 10, 20}
	d.pop_back(); // d = {5, 10}
	d.push_front(1); // d = {1, 5, 10}

	cout << d.front() << " " << d.back() << endl; // imprime 1 10.
	cout << d[1] << endl; // imprime o valor 5.

	return 0;
}
```

<!-- !!! Warning "Atenção a essa estrutura"
    É tentador pensar que essa estrutura de dados é simplesmente um `!cpp vector` melhorado, o que teoricamente é, mas na prática ele tem alguns problemas notáveis de tempo e memória que vocês devem tomar cuidado. Na maioria dos problemas você pode usar um ou outro tranquilamente, mas existem extremos onde usar deque pode causar *Memory Limit Exceed* ou *Time Limit Exceed*. -->

### Set

**Declaração:** `#!cpp set<T> S;`, onde $T$ é o tipo dos elementos da estrutura.

Estrutura de dados que mantém um conjunto de elementos únicos de forma ordenada. É implementado usando uma árvore <a href="https://pt.wikipedia.org/wiki/%C3%81rvore_rubro-negra" target="_blank">rubro negra</a>.

**Funções Básicas:**

+ $\texttt{insert}$: Adiciona um elemento no set, caso ainda não exista. Tem complexidade $\mathcal{O}(\log_2 N)$, onde $N$ é a quantidade de elementos no set atualmente.
+ $\texttt{erase}$: Remove um elemento do set. Ele precisa existir antes de usar esse método. Caso contrário, o programa pode dar $\texttt{runtime error}$. Complexidade: $\mathcal{O}(\log_2 N)$.
+ $\texttt{find}$: Procura um elemento no set. Se ele existir, retorna o iterador para esse elemento. Caso contrário, retorna o iterador para o final do set, chamado de $\texttt{end}$. Complexidade: $\mathcal{O}(\log_2 N)$.
+ $\texttt{lower_bound}$: Retorna o primeiro elemento que é maior ou igual à um número alvo. Complexidade: $\mathcal{O}(\log_2 N)$.
+ $\texttt{upper_bound}$: Retorna o primeiro elemento que é maior do que um número alvo. Complexidade: $\mathcal{O}(\log_2 N)$.

**Exemplo:**

```cpp title="set.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	set<int> S;

	S.insert(5);
	S.insert(1);
	S.insert(8);
	S.insert(5); // ignorado, o 5 já existe. S = {1, 5, 8}

	for(int x: S) cout << x << " "; // imprime 1 5 8 (sempre ordenado).
	cout << endl;

	if(S.find(8) != S.end()) cout << "8 existe" << endl; // imprime "8 existe".

	S.erase(1); // S = {5, 8}

	cout << *S.lower_bound(5) << endl; // imprime o valor 5 (primeiro >= 5).
	cout << *S.upper_bound(5) << endl; // imprime o valor 8 (primeiro > 5).

	return 0;
}
```

### Multiset

**Declaração:** `#!cpp multiset<T> S;`, onde $T$ é o tipo dos elementos da estrutura.

É uma estrutura de dados que mantém os elementos ordenados. É bastante semelhante ao $\texttt{set}$, mas contém elementos repetidos. As funções que existem no $\texttt{set}$ também existem no $\texttt{multiset}$, com algumas mudanças:

+ A função $\texttt{erase}$, quando aplicada em um elemento, apaga todas as ocorrências dele no multiset. Se o seu objetivo é apagar apenas uma ocorrência, existem duas formas de contornar isso:
    + Use a função $\texttt{find}$ no elemento que deseja apagar para encontrar o iterador dele. Após isso, use $\texttt{erase}$ nesse iterador. Com isso, você apaga apenas essa referência do seu conjunto.
    + Use a função $\texttt{extract}$, disponível a partir do $\texttt{C++17}$, que recebe como parâmetro um valor e apaga apenas uma ocorrência do valor no conjunto. Essa função tem $\mathcal{O}(\log_2 N)$ de complexidade.

**Exemplo:**

```cpp title="multiset.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	multiset<int> ms;

	ms.insert(3);
	ms.insert(3);
	ms.insert(7);
	ms.insert(3); // ms = {3, 3, 3, 7}

	cout << ms.size() << endl; // imprime o valor 4.
	cout << ms.count(3) << endl; // imprime o valor 3.

	ms.erase(ms.find(3)); // apaga apenas UMA ocorrência. ms = {3, 3, 7}
	cout << ms.count(3) << endl; // imprime o valor 2.

	ms.erase(3); // apaga TODAS as ocorrências do 3. ms = {7}
	cout << ms.size() << endl; // imprime o valor 1.

	return 0;
}
```

### Map

**Declaração:** `#!cpp map<T1,T2> M;`, onde $T1$ é o tipo da chave (*key*) e $T2$ é o tipo do valor (*value*).

Um $\texttt{map}$ é uma estrutura de dados que guarda informações na forma de chave/valor. Assim como o $\texttt{set}$, ele é implementado usando uma árvore <a href="https://pt.wikipedia.org/wiki/%C3%81rvore_rubro-negra" target="_blank">rubro negra</a>, garantindo que os elementos fiquem sempre ordenados pela chave.

Ele possui funções muito semelhantes ao $\texttt{set}$, porém opera sobre pares de dados em vez de elementos isolados.

Algumas diferenças incluem:
+ A forma de armazenamento do $\texttt{set}$ é apenas um valor, enquanto a do $\texttt{map}$ é um par de chave/valor, com a ordenação baseado na chave;
+ O $\texttt{map}$ possui acesso indexado (usando o operador []), enquanto o set não possui.

**Funções Básicas:**

+ Operador $\texttt{[]}$: Atribui ou atualiza o valor associado à chave. Se a chave não existe, o operador a cria automaticamente e atribui o valor padrão do tipo $T2$ (por exemplo, se for um inteiro, ele atribui o valor $0$ como valor inicial. Se você quer saber da existência de uma chave sem alterar o $\texttt{map}$, utilize o método $\texttt{count}$ ou $\texttt{find}$).
+ $\texttt{insert}$: Insere um par do tipo $pair<const \space chave, valor>$ no map. Se a chave já existir, a operação é ignorada e o valor não é sobrescrito.
+ $\texttt{find}$: Procura uma chave no $\texttt{map}$. Se a chave existir, retorna um iterador para essa chave. Caso contrário, retorna $\texttt{end()}$.
+ $\texttt{count}$: Retorna $1$ caso a chave exista no $\texttt{map}$. Retorna 0 caso contrário.
+ $\texttt{erase}$: Remove a chave e seu valor associado do $\texttt{map}$.

A complexidade de todas as operações citadas acima é $\mathcal{O}(\log N)$.

**Exemplo:**

```cpp title="map.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	map<string,int> M;

	M["ana"] = 10; // cria a chave "ana" com valor 10.
	M["bia"] = 7;
	M["ana"] += 5; // atualiza o valor de "ana" para 15.
	M.insert({"carlos", 3});
	M.insert({"bia", 100}); // ignorado, a chave "bia" já existe.

	cout << M["bia"] << endl; // imprime o valor 7.

	if(M.count("davi") == 0) cout << "davi nao existe" << endl; // imprime "davi nao existe".

	auto it = M.find("carlos");
	if(it != M.end()) cout << it->first << " " << it->second << endl; // imprime "carlos 3".

	M.erase("bia"); // remove a chave "bia" e seu valor.

	for(auto p: M) cout << p.first << " " << p.second << endl; // imprime "ana 15" e depois "carlos 3" (ordenado pela chave).

	return 0;
}
```

## Algoritmos
Existem também vários algoritmos que já estão prontos na biblioteca padrão da linguagem C++. Abaixo vão alguns deles.

### Sort

**Sintaxe:** `#!cpp sort(v.begin(), v.end());` ou `#!cpp sort(v.begin(), v.end(), comp)`, onde $v$ é um vector.

Ordena os elementos de um intervalo em ordem crescente (por padrão) utilizando o algoritmo IntroSort (Heap Sort, Merge Sort e Insertion Sort).

+ **Complexidade:** $\mathcal{O}(N \log_2 N)$, onde $N$ é a quantidade de elementos no intervalo.
+ **Comparador Customizado:** é possível passar uma função booleana como parâmetro para alterar o critério de ordenação para o que você desejar, como ordem decrescente, por exemplo.

**Exemplo:**

```cpp title="sort.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

bool comp(pair<int,int> a, pair<int,int> b) {
	return a.second < b.second; // ordena pelo segundo elemento do par.
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	vector<int> v = {5, 2, 9, 1, 7};

	sort(v.begin(), v.end()); // ordem crescente.
	for(int x: v) cout << x << " "; // imprime 1 2 5 7 9
	cout << endl;

	sort(v.begin(), v.end(), greater<int>()); // ordem decrescente.
	for(int x: v) cout << x << " "; // imprime 9 7 5 2 1
	cout << endl;

	vector<pair<int,int>> p = {{1, 30}, {2, 10}, {3, 20}};

	sort(p.begin(), p.end(), comp); // comparador customizado.
	for(auto x: p) cout << x.first << " "; // imprime 2 3 1
	cout << endl;

	return 0;
}
```

### Reverse

**Sintaxe:** `#!cpp reverse(v.begin(), v.end());`

Inverte a ordem dos elementos de um intervalo.

+ **Complexidade:** $\mathcal{O}(N)$, onde $N$ é a quantidade de elementos no intervalo.

**Exemplo:**

```cpp title="reverse.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	vector<int> v = {1, 2, 3, 4, 5};
	reverse(v.begin(), v.end()); // inverte o vector inteiro.
	for(int x: v) cout << x << " "; // imprime 5 4 3 2 1
	cout << endl;

	string s = "maratona";
	reverse(s.begin(), s.end()); // também funciona em strings.
	cout << s << endl; // imprime "anotaram".

	return 0;
}
```

### Next Permutation / Prev Permutation

**Sintaxe:** `#!cpp next_permutation(v.begin(), v.end());`

Reorganiza o intervalo para a próxima permutação lexicográfica. Retorna $\texttt{true}$ se a próxima permutação existe ou $\texttt{false}$ caso contrário.

+ **Complexidade:** $\mathcal{O}(N)$ por chamada.

**Exemplo:**

```cpp title="next_permutation.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	vector<int> v = {1, 2, 3}; // precisa estar ordenado para gerar todas as permutações.

	do {
		for(int x: v) cout << x << " ";
		cout << endl;
	} while(next_permutation(v.begin(), v.end()));
	// imprime: 1 2 3 / 1 3 2 / 2 1 3 / 2 3 1 / 3 1 2 / 3 2 1

	return 0;
}
```

### Swap

**Sintaxe:** `#!cpp swap(a,b);`, onde $a,b$ são duas variáveis de mesmo tipo.

Troca o valor de duas variáveis do mesmo tipo.

+ **Complexidade:** $\mathcal{O}(1)$ para tipos primitivos (int, long long, double), $\texttt{vector}$, $\texttt{string}$ e contêineres da STL. O motivo de ser $\mathcal{O}(1)$ para essas estruturas é porque o que é feito é apenas a troca dos ponteiros internos delas, e não uma troca um a um dos valores das estruturas.

**Exemplo:**

```cpp title="swap.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	int a = 3, b = 8;
	swap(a, b); // a = 8, b = 3
	cout << a << " " << b << endl; // imprime 8 3.

	vector<int> v1 = {1, 2, 3}, v2 = {9, 9};
	swap(v1, v2); // troca os vectors inteiros em O(1).
	cout << v1.size() << " " << v2.size() << endl; // imprime 2 3.

	return 0;
}
```

### Min / Max

**Sintaxe:** `#!cpp min(a,b);` ou `#!cpp min({a,b,c,d});`

Retorna o mínimo/máximo entre duas variáveis do mesmo tipo. Se usado em uma string/vector, retorna a menor string/vector lexicográfico.

+ **Complexidade:** $\mathcal{O}(1)$ ou $\mathcal{O}(N)$, com $N$ sendo o tamanho da lista de inicialização, que é o segundo caso mostrado na sintaxe.

**Exemplo:**

```cpp title="minmax.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cout << min(3, 7) << endl; // imprime o valor 3.
	cout << max(3, 7) << endl; // imprime o valor 7.
	cout << max({4, 9, 2, 6}) << endl; // imprime o valor 9 (lista de inicialização).
	cout << min(string("abc"), string("abd")) << endl; // imprime "abc" (menor lexicograficamente).

	int ans = 0;
	ans = max(ans, 15); // padrão comum: atualizar o maior valor encontrado.
	cout << ans << endl; // imprime o valor 15.

	return 0;
}
```

### GCD / LCM

**Sintaxe:** `#!cpp gcd(a,b);` e `#!cpp lcm(a,b);`

Calcula o Máximo Divisor Comum e o Mínimo Múltiplo Comum entre dois números inteiros.

+ **Complexidade:** $\mathcal{O}(\log(\min(a,b)))$.

**Exemplo:**

```cpp title="gcd_lcm.cpp" linenums="1"
#include<bits/stdc++.h>
using namespace std;

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cout << gcd(12, 18) << endl; // imprime o valor 6.
	cout << lcm(4, 6) << endl; // imprime o valor 12.

	long long a = 1000000000LL, b = 750000000LL;
	cout << gcd(a, b) << endl; // imprime o valor 250000000 (os dois argumentos devem ter o mesmo tipo).

	return 0;
}
```

!!! Tip "Pro Tip"
    Conhecer as estruturas e algoritmos básicos da STL vão te ajudar bastante na sua jornada em programação competitiva.

## Lista de exercícios

- <a href="https://cses.fi/problemset/task/1621" target="_blank">CSES - Distinct Numbers</a>
- <a href="https://neps.academy/br/exercise/276" target="_blank">OBI - Copa do Mundo</a>
- <a href="https://neps.academy/br/exercise/2233" target="_blank">Neps Academy - Mini Dicionário</a>
- <a href="https://neps.academy/br/exercise/492" target="_blank">OBI - Sinuca</a>
- <a href="https://neps.academy/br/exercise/252" target="_blank">OBI - Frequência na aula</a>
- <a href="https://neps.academy/br/exercise/1486" target="_blank">OBI - Zero para Cancelar</a>
- <a href="https://neps.academy/br/exercise/253" target="_blank">OBI - Times</a>
- <a href="https://neps.academy/br/exercise/2070" target="_blank">OBI - Bombom</a>
- <a href="https://neps.academy/br/exercise/271" target="_blank">OBI - Expressões</a>
- <a href="https://olimpiada.ic.unicamp.br/pratique/p2/2015/f1/quebra/" target="_blank">OBI - Quebra-cabeça</a>