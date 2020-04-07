ROS Trike

* roslaunch ema_fes_cycling trike.launch
    * Esse comando dá inicio à tudo. O arquivo trike.launch é um ROS launch file (script para rodar vários nós ao mesmo tempo). Quando chamado, inicializa o servidor de parâmetros e diversos nós do ROS.
    * rosparam - carrega as variaveis do arquivo de configuracao pro servidor de parametros ROS.
    * Os arquivos referenciados pelo rosparam são arquivos de configuração, extensão yaml, por exemplo: imu.yaml (durante o experimento, entre um teste e outro, esses arquivos que devem ser alterados).
    * node - da start no arquivo imu_node.py que usa o servidor para ter as variáveis de configuração. Explicação desse arquivo a seguir:

* Repositório yostlabs
    * libs - biblioteca de fabrica das IMUs
    * scripts - todo código escrito pro projeto
    * config - arquivos de configuração dos dispositivos
    * launch - ROS launch files 

* imu_node.py

	(linha): comentário
	
	12: inicialização do ROS node

	15: imu_manager: 
  objeto que tem funcoes e campos para gerenciar imu / permite comunicacao com imus / o objetivo do imu_node não é implementar nada de como lidar com imus. O imu_manager (classe IMU) é pra isso. / nao tem nada a ver com ROS / ta dentro de scripts > ema > modules > imu  / será explicado mais a frente em imu.py

IMPORTANTE: imu_manager = imu.IMU(rospy.get_param('/ema/imu'))
   get_param: da forma como está o trike.launch, na hora que o codigo puxa os parâmetros de configuração ele só passa os parametros de imu

	19: faz lista dos topicos publicados / pra cada imu cria dois publishers (dados e botões) / criação do dicionario de publishers (a chave é o nome da imu, o valor é o objeto publisher)

	24: taxa de atualização do loop, taxa de amostragem constante, mantem o loop com taxa fixa no ROS ( linha 160 - sleep variável, deveria dar um tempo extra depois de executar o loop )

	27: loop da imu

	30: pega o timestamp do inicio do loop

	31: frame_id: (veja TF da wiki ROS)

OBS: 3 opções no loop IMU - polling, streaming padrão ou streaming broadcast

	33: Polling

	40: pega quaternion, gyro e acelerometro para cada IMU

	56: sinal negativo do acelerometro, diferente sistema de coordenadas, IMU tem z negativo, ROS tem z positivo

	65: streaming padrão / uma mensagem por imu / pra cada uma vê separadamente as mensagens

	74: única comunicação com dongle / idx: indexação dos bytes da mensagem

	105:  print type(streaming_data) / pode remover

	109: botões / tuple - se além do estado dos botões for pedido algum outro dado (quat, gyro, accel) para a IMU, essas informações de botão serão enviadas como 'tuple' / else - quando é pedido só o botão

	120: broadcast / manda todas IMUs fazerem streaming / nao é tão usado atualmente / getStreamingBatch - manda dados de todas IMUs conectadas no dongle

	156: ATENÇÃO! Pode ser um grande problema. / try na linha 29 - tenta fazer tudo que ta nesse escopo, se der erro, vai pro except TypeError da 156 / Indica algum erro de por algum motivo quando o dongle recebe uma msg ruim da IMU
  usar roslog com erro - melhor / bom investigar / não deve ocorrer frequentemente
  
	165: if __name__ chamada da função main / try, except - exceção de tratamento de erro / Ctrl+C no terminal interrompe normalmente (pass)


OBS: nao rola dar rosrun so no nó da imu pq nao carrega o servidor de parametros, tem que ser sempre roslaunch.


* ema > modules > imu.py
    * Espécie de "arquivo biblioteca" pessoal, usado para lidar com a própria biblioteca da yostlabs.
    * config_dict - usado no imu_node.py passando somente os parametros da imu para a classe






Foram feitos testes para análise da frequencia das iMUs com os arquivos salvos em "yostlabs_3space_imu/scripts/". Para criação dos arquivos foi tomado como base o arquivo "imu_serial" e o exemplo da Yost API em "yostlabs_3space_imu/scripts/ema/libs/yei/examples". A seguir uma descrição dos resultados e de cada script criado:

* imu_api_node.py - inicializa um ROS node que publica no ROS topic "imu/data" dados adquiridos por meio das funções da Yost API.
  - Foi obtida uma constância de aproximadamente 50 Hz.

* imu_noapi_node.py - inicializa um ROS node que publica no ROS topic "imu/data" dados adquiridos por meio do protocolo serial.
  - Foi obtida uma constância de aproximadamente 160 Hz.

* imu_teste_node.py - este é o arquivo usado para execução, os arquivos anteriores servem simplesmente para salvar o código.

Pode ser necessária a permissão para executar o arquivo:
`chmod +x imu_teste_node.py`

Para executar:
`rosrun yostlabs_3space_imu imu_teste_node.py`

OBS: `dos2unix imu_teste_node.py` foi usado para corrigir o erro `$'\r': command not found`.





O branch "no_api" do repositório "yostlabs_3space_imu" foi criado para adaptar o código a uma nova estrutura, onde não é utilizada a Yost API e sim comunicação serial.

Até então todas as modificações tem sido feitas especificamente para o ROS Trike, sendo necessárias várias outras alterações para generalizar o código. Como por exemplo tratar o parâmetro "streaming_slots" de configuração (no arquivo imu.yalm).


Foram feitos testes com uma IMU wireless em um ROS node separado executando somente "imu_node.py" obtendo a mesma taxa de ~100Hz observada antes no node "ema_fes_cycling". Para executar configure o arquivo "imu.yaml" do repositório "yostlabs_3space_imu" e faça:
`roslaunch yostlabs_3space_imu imu.launch`
Edite o arquivo "imu.launch" se necessário.

Executando o "imu.launch" como único node, foi descoberto que com uma IMU a frequência era ~100Hz e surpreendentemente com duas a frequência aumentava para ~130Hz para uma (pedal) e a outra fica em torno de ~5Hz (nova).