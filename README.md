
# Vulnerabilidades e Respostas

Yan Kayo Dias Da Cruz
Alexandre Rezende Goulart

# INTRODUÇÃO
Esse trabalho corresponde a o incidente real ocorrido no laboratório de informática, que envolveu um acesso não autorizado via SSH à máquina principal do laboratório, por meio da rede local, utilizada por alunos e professores para fins acadêmicos. 
O objetivo aqui é atuar como uma equipe de consultoria em segurança, encontrando cinco vulnerabilidades no ambiente em questão (laboratório de informática) detalhá-los, apresentando um diagnóstico completo e um plano de ação robusto para a universidade. 
 
# METODOLOGIA 
	 A metodologia deste trabalho se concentrou na investigação de um incidente de segurança ocorrido no laboratório de informática, com ênfase em encontrar vulnerabilidades  e prevenir as máquinas do laboratório contra tais vulnerabilidades. O primeiro passo envolveu a coleta de dados sobre o ambiente, como a estrutura da rede, os sistemas utilizados e suas políticas de acesso. Em seguida, foram examinados os registros de autenticação para uma visão mais clara da origem e a metodologia da invasão via SSH. Com essas informações, foram identificadas as principais vulnerabilidades de segurança e avaliado o risco associado a cada uma, levando em conta tanto o impacto quanto a probabilidade de exploração. Por último, foi desenvolvido um plano de ação que inclui medidas técnicas e administrativas destinadas a fortalecer a segurança do ambiente, fundamentado em boas práticas e normas de segurança da informação, como a ISO/IEC 27001 e o NIST. 

# RESULTADOS

# Análise de Vulnerabilidades e Vetores de Ataque

	1.1 Identificação de Vulnerabilidades
Ao analisar o incidente ocorrido no laboratório foi possível identificar diversas vulnerabilidades que facilitam o acesso não autorizado via SSH. Entre as vulnerabilidades destacam-se uso de senhas fracas ou previsíveis pelos usuários, a ausência de autenticação de dois fatores e a permissibilidade do ambiente de rede que permite a comunicação aberta entre as máquinas e os servidores. Mesmo que o SSH seja um protocolo reconhecido pela sua segurança ele pode se tornar um vetor de ataque significativo quando suas configurações são inadequadas, como no caso do login remoto do root estar habilitado e não haver restrições de IP para acesso externos

  1.2 Análise dos Vetores de Ataque
	Na invasão, o invasor usou múltiplas técnicas e vetores de ataque. A pensamento lógico foi empregada na obtenção de credenciais, seja por observação direta ou por informações acessíveis aos usuários, mostrando a vulnerabilidade humana no contexto de segurança. ao utilizar o SSH para acessar remotamente a máquina principal do laboratório, constituiu- se o principal ponto de entrada, para que o invasor explorasse falhas  de configuração e senhas frágeis para obter um elevado privilégio no sistema. Em seguida, pode-se caracterizar o ocorrido como um ataque multifacetado, quando o invasor realizou manipulações nos recursos do laboratório, também demonstrando ser capaz de explorar de forma coordenada, tanto vulnerabilidades humanas quanto técnicas do sistema
  
  1.3  Mapeamento de Vulnerabilidades
A análise de vulnerabilidades revelou fragilidades significativas que permitiram ao atacante contornar as medidas de segurança existentes. Entre as fragilidades mais notáveis, destaca a falta de segurança na rede interna, que permitiu o acesso aos servidor principal a partir de qualquer dispositivo conectado na rede. Além disso, a ausência de atualizações constantes de segurança e de sistema deixou o ambiente vulnerável a ataques conhecidos. A falta de monitoramento centralizado também dificultou a detecção antecipada das atividades maliciosas. Práticas administrativas inadequadas, como o compartilhamento de senhas e falta de treinamento em segurança para os usuários, aumentaram ainda mais os riscos e facilitaram o acontecimento. Esse conjunto de vulnerabilidades ressalta a necessidade urgente de uma abordagem de segurança abrangente que combine medidas técnicas, procedimentais e de treinamento para proteger os ativos do laboratório.

# Análise Forense Digital e Resposta a Incidentes 

No meio digital a analise florense tem como objetivo preservar, identificar e examinar evidencias sobre o dado incidente de segurança ocorrido, garantindo a reconstrução dos eventos  de forma detalhada, por meio da integridade das informações que foram coletadas. E assim obtendo a validade técnica e legal das evidencias, e para isso é fundamental que o processo seja conduzido seguindo padrões de resposta a incidentes e investigação digital   adotados internacionalmente.

  2.1 Cadeia de custódia
a cadeia de custodia é um dos pilares da pericia digital, porque garante a integridade das evidencias coletadas e provam que durante a investigação não houve nenhuma alteração.  Portanto neste caso, o método padrão empregado inclue a criação de forma imediata de uma cópia florense do disco da maquina invadida, utilizando ferramentas que permitem de bits do hardware, como dd,FTK imager e Autopsy. Apos a copia o disco original é lacrado e armazenado em um lugar seguro, e a copia feita anteriormente, é levada para análise. Alem disso durante a investigação, coleta e análise de dados, devem ser documentados, registrando horários, data, procedimentos adotados e  responsaveis. Tal registro detalhado  é essencial para que em um processo judicial  as evidencias sejam aceitas e garante sua confiabilidade e rastreabilidade.



