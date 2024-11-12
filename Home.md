# 1. Introdução 

### **Descrição Geral**

O GroovePlay é um aplicativo de música desenvolvido para dispositivos Android. Ele permite 
ao usuário visualizar e reproduzir músicas armazenadas localmente no dispositivo, utilizando 
uma interface simples e intuitiva. O usuário pode navegar pela biblioteca de músicas, 
selecionar uma faixa para tocar, pausar ou avançar para a próxima faixa, além de acompanhar 
o progresso da reprodução através de uma barra de progresso.

### **Motivação**

O GroovePlay foi desenvolvido para explorar a criação de um player de música com 
funcionalidades essenciais, como controle de reprodução e gerenciamento de lista de músicas. 
O projeto foi uma oportunidade para aplicar conhecimentos de programação orientada a 
objetos, padrões de projeto e práticas de boas práticas de desenvolvimento, especialmente no 
contexto do desenvolvimento Android.

## Prints das telas
Login:
![image](https://github.com/user-attachments/assets/f2aeed31-f7ac-4655-95db-fcd7db6aed0e)
Registrar:
![image](https://github.com/user-attachments/assets/2281e799-b681-4433-bb56-6330e99ad0ee)
Principal:
![image](https://github.com/user-attachments/assets/6865abfd-9223-400a-83e3-9eb81b01a5dd)
Player:
![image](https://github.com/user-attachments/assets/57d6ca5f-3412-4f01-8266-50d72970c063)



# 2. Padrões de Projeto

### **Template Method (Login)**

O Template Method foi aplicado no fluxo de login para definir uma sequência padrão de 
autenticação que pode ser adaptada de acordo com o tipo de usuário (por exemplo, usuário 
comum ou administrador). Esse padrão ajuda a manter a estrutura de autenticação consistente, 
com flexibilidade para ajustar o comportamento específico em subclasses.
```ruby
 public abstract class UserLoginTemplate {

 public final void loginProcess() {

 validateCredentials();

 authenticateUser();

 redirectToHome();

 }
 protected abstract void validateCredentials();

 protected abstract void authenticateUser();
 
 private void redirectToHome() {

 // Redireciona para a tela principal
 }
 }
``````
### **Singleton (MediaPlayer)**

O padrão Singleton foi utilizado para o gerenciamento da instância de MediaPlayer, 
garantindo que apenas uma instância ativa controle a reprodução de música. Isso evita a 
criação de múltiplas instâncias, que poderiam causar problemas de desempenho e consumo de 
recursos.
```ruby
public class MediaPlayerSingleton {
 static MediaPlayer instance;
 public static MediaPlayer getInstance() {
 if (instance == null) {
 instance = new MediaPlayer();
 }
 return instance;
 }
}
``````
### **Adapter (RecyclerView)**

O padrão Adapter é usado implicitamente pelo MusicListAdapter para adaptar a lista de 
músicas para exibição no RecyclerView. O Adapter conecta os dados (lista de músicas) com 
a interface gráfica (RecyclerView) e permite manipular cada item individualmente.
```ruby
public class MusicListAdapter extends RecyclerView.Adapter<MusicListAdapter.ViewHolder> {
 ArrayList<Music> musicList;
 Context context;
 public MusicListAdapter(ArrayList<Music> musicList, Context context) {
 this.musicList = musicList;
 this.context = context;
 }
 // métodos onCreateViewHolder, onBindViewHolder e getItemCount
}
``````
### **Observer (Atualização da Interface do Player):**

O padrão Observer atualização da interface enquanto a música é reproduzida com o uso de Handler
para atualizar o SeekBar e outras informações. A interface gráfica "observa" o progresso da música e 
atualiza a barra de progresso e o botão de play/pause em tempo real.
```ruby
 seekBar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
            @Override
            public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
                if(mediaPlayer!=null && fromUser){
                    mediaPlayer.seekTo(progress);
                }
            }
````````
### **Strategy (Permisões de acordo com versão do Android)**

O Strategy permite que as ações necessárias para o pedido de permissões seja lidado pelas versões <= andorid 12 e >= android 13.
Organização: Cada lógica específica de versão está isolada, o que facilita a manutenção e extensão do código.

Extensibilidade: Adicionar novas versões (caso sejam necessárias permissões diferentes no futuro) é simples, bastando implementar novas estratégias.

Desacoplamento: A MainActivity não precisa conhecer detalhes das permissões específicas de cada versão.
```ruby

public interface PermissionStrategy {
    boolean permissionCheck();
    void permissionRequest();
}

public class Android12Permission implements PermissionStrategy {
    private final Context context;

        public Android12Permission(Context context) {
        this.context = context;
    }

    @Override
    public boolean permissionCheck() {
        int result = ContextCompat.checkSelfPermission(context, Manifest.permission.READ_EXTERNAL_STORAGE);
        return result == PackageManager.PERMISSION_GRANTED;
    }



    @Override
    public void permissionRequest() {
        if (ActivityCompat.shouldShowRequestPermissionRationale((MainActivity) context, Manifest.permission.READ_MEDIA_AUDIO)) {
            Toast.makeText(context, "Read permission is needed to this work!..", Toast.LENGTH_SHORT).show();
        } else {
            ActivityCompat.requestPermissions((MainActivity) context, new String[]{Manifest.permission.READ_MEDIA_AUDIO}, 123);
        }
    }
}

public class Android13Permission implements PermissionStrategy {
    private final Context context;

    public Android13Permission(Context context) {
        this.context = context;
    }

    @Override
    public boolean permissionCheck() {
        int result = ContextCompat.checkSelfPermission(context, Manifest.permission.READ_MEDIA_AUDIO);
        return result == PackageManager.PERMISSION_GRANTED;
    }

    @Override
    public void permissionRequest() {
        if (ActivityCompat.shouldShowRequestPermissionRationale((MainActivity) context, Manifest.permission.READ_EXTERNAL_STORAGE)) {
            Toast.makeText(context, "Read permission is needed to this work!.", Toast.LENGTH_SHORT).show();
        } else {
            ActivityCompat.requestPermissions((MainActivity) context, new String[]{Manifest.permission.READ_EXTERNAL_STORAGE}, 123);
        }
    }
}


``````
# 3. Princípios de Projeto

### **Responsabilidade Única (SRP)**

Cada classe do sistema foi projetada para realizar uma única função. Por exemplo, Music é 
responsável por armazenar dados das músicas, MediaPlayerSingleton gerencia a 
instância do reprodutor de mídia, e MusicListAdapter é responsável por configurar a 
exibição das músicas em uma lista.
```ruby
public class Music implements Serializable {
 private String path;
 private String title;
 private String duration;
 public Music(String path, String title, String duration) {
 this.path = path;
 this.title = title;
 this.duration = duration;
 }
 // Getters e Setters
}
``````
### **Aberto/Fechado (OCP)**

O código foi escrito para ser extensível, permitindo adicionar novos tipos de login sem modificar 
o código existente. O Template Method no processo de login exemplifica esse princípio, já 
que permite implementar diferentes variações de autenticação sem alterar a estrutura principal.
```ruby
public class AdminLogin extends UserLoginTemplate {
 @Override
 protected void validateCredentials() {
 // Validação específica para administrador
 }
 
 @Override
 protected void authenticateUser() {
 // Autenticação específica para administrador
 }
}
``````
### **Inversão de Dependência (DIP)**

As dependências, como a lista de músicas no adaptador MusicListAdapter, são injetadas 
de fora, permitindo que a classe funcione independentemente dos dados que está 
processando. Esse princípio facilita a testabilidade e a manutenção.
```ruby
public class MusicListAdapter extends RecyclerView.Adapter<MusicListAdapter.ViewHolder> {
 ArrayList<Music> musicList;
 Context context;
 public MusicListAdapter(ArrayList<Music> musicList, Context context) {
 this.musicList = musicList;
 this.context = context;
 }
public class MusicListAdapter extends RecyclerView.Adapter<MusicListAdapter.ViewHolder> {
 ArrayList<Music> musicList;
 Context context;
 public MusicListAdapter(ArrayList<Music> musicList, Context context) {
 this.musicList = musicList;
 this.context = context;
 }
}
````````
# 4. Framework

### **Android MediaPlayer**

O MediaPlayer do Android foi escolhido para gerenciar a reprodução de áudio, pois oferece 
uma API simples para manipular arquivos de áudio locais e oferece suporte a operações como 
iniciar, pausar e parar a reprodução.
```ruby
mediaPlayer.setDataSource(actualMusic.getPath());
mediaPlayer.prepare();
mediaPlayer.start();
````````
### **Vantagens e Desvantagens**

**Vantagens:** Fácil de implementar e permite controle detalhado sobre o áudio. Integrado ao 
Android, o que facilita a compatibilidade.

**Desvantagens:** Algumas operações exigem atenção ao ciclo de vida (como liberar a instância 
quando não é mais necessária). O MediaPlayer não é ideal para streaming de áudio, limitando 
o aplicativo a arquivos locais.

# 5. Conclusão

### **Lições Aprendidas**

Trabalhar com os padrões Singleton e Template Method trouxe uma organização clara e 
facilitou a manutenção do código, além de deixar o sistema mais preparado para crescer no 
futuro. O Singleton foi fundamental para gerenciar o reprodutor de música, garantindo que 
sempre houvesse uma única instância controlando a reprodução, o que simplificou bastante o 
código. Já o Template Method ajudou a definir um fluxo consistente de autenticação, mas com 
a flexibilidade necessária para atender diferentes tipos de usuários. Com esses padrões, ficou 
claro como uma arquitetura bem pensada, onde cada classe e método tem um papel 
específico, faz toda a diferença — facilita o entendimento, a organização e a adaptação do 
sistema.

### **Dificuldades Encontradas**

Um dos desafios mais marcantes foi sincronizar o estado do MediaPlayer com a interface, 
especialmente ao atualizar o progresso da música em tempo real. Foi um processo que exigiu 
bastante atenção, já que pequenos atrasos ou desajustes poderiam impactar a experiência do 
usuário. Além disso, implementar o Template Method para o login de diferentes tipos de 
usuários exigiu um bom planejamento para manter a estrutura de autenticação consistente, 
sem perder a flexibilidade necessária para cada perfil. Essas dificuldades reforçaram a 
importância de um bom planejamento arquitetural e de escolher padrões de projeto que 
realmente atendam às necessidades específicas do sistema.

### 6. Autores 

* Ana Júlia Peixoto Simões 
* Carlos Eduardo Costa Prado
* Matheus Antonio Pereira Mendes 
* Matheus Marques Mendes Pereira