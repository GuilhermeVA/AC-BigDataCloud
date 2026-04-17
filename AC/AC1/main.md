Questão 1: **ENADE 2018 (adaptada)**: A computação em nuvem tem revolucionado a forma como as empresas adquirem e gerenciam recursos de TI. Considerando os modelos de implantação, avalie as afirmações:

I. Na nuvem pública, os recursos são provisionados para uso exclusivo de uma única organização.II. A nuvem híbrida permite a orquestração entre infraestruturas on-premises e em nuvem pública.III. Na nuvem comunitária, a infraestrutura é compartilhada por organizações com interesses comuns.

É correto o que se afirma em:
Resposta: II e III, apenas




Questão 2: Uma empresa brasileira de tecnologia está migrando seus sistemas para a AWS e precisa escolher uma região para hospedar sua aplicação principal. O público-alvo são usuários brasileiros, e a empresa tem requisitos de baixa latência e conformidade com a LGPD.

Qual região AWS atende melhor a esses requisitos?
Resposta: sa-east-1 (São Paulo)




Questão 3: **ENADE 2021 (adaptada)**: Considere o seguinte cenário: uma startup deseja lançar um aplicativo mobile e precisa de infraestrutura de TI. Os fundadores querem minimizar investimentos iniciais e pagar apenas pelos recursos utilizados, com capacidade de escalar automaticamente conforme a demanda.

Qual característica da computação em nuvem atende diretamente a essa necessidade?
Resposta: Elasticidade



Questão 4: Sobre o Modelo de Responsabilidade Compartilhada da AWS, analise as afirmativas:

1. A AWS é responsável pela segurança **da** nuvem (hardware, software, infraestrutura global)
2. O cliente é responsável pela segurança **na** nuvem (dados, configurações, acesso)
3. Em serviços gerenciados como RDS, a AWS também gerencia o sistema operacional

Estão corretas:
Resposta: 1, 2 e 3



Questão 5: Uma empresa deseja migrar seu data center para a nuvem para reduzir custos. Atualmente, ela possui servidores físicos que custam R$ 100.000,00 em Capex (investimento inicial) e R$ 20.000,00 anuais em manutenção.

Qual é a principal vantagem financeira ao migrar para um modelo OpEx na nuvem?
Resposta: Eliminação de investimentos iniciais altos, pagando pelo uso




Questão Discursiva 1: ENADE 2019 (adaptada): Uma empresa de médio porte do setor varejista está planejando expandir suas operações de e-commerce. Atualmente, toda a infraestrutura de TI é própria (on-premises) e está localizada em um único data center na cidade de São Paulo. Durante a Black Friday do ano passado, o site ficou indisponível por 4 horas devido à sobrecarga nos servidores, resultando em prejuízos significativos.

Considerando esse cenário, responda:

1. Como a migração para a computação em nuvem AWS poderia resolver o problema de indisponibilidade durante picos de demanda?
R: A migração para a nuvem iria garantir elasticidade e escalabilidade para o site, permitindo disponibilidade mesmo em momentos de pico.

2. Explique como o modelo de elasticidade da nuvem funcionaria nesse caso específico.
R: Nesse caso específico a nuvem funcionaria garantindo disponibilidade para o site pois mesmo em momentos de pico, a infraestrutura da AWS garante recursos praticamente infinitos sob demanda, portanto ao invés do site cair, a nuvem apenas detectaria o aumento de tráfego e provisionaria novos recursos automaticamente.

3. Cite dois serviços AWS que poderiam ser utilizados para garantir alta disponibilidade e justifique sua escolha.
R: A empresa poderia implementar o EC2, que é o serviço responsável por  implementar elasticidade. Através do monitoramento das instâncias ele adiciona ou remove servidores automaticamente com base na demanda. A empresa também poderia usar o Elastic Beanstalk, que garante que as melhoras praticas para alta disponibilidade sejam aplicadas sem esforço manual, pois esse serviço configura automaticamente o auto scalling e o load balancer.


Questão Discursiva 2:
Uma startup de tecnologia educacional (EdTech) está desenvolvendo uma plataforma de cursos online que oferecerá vídeo-aulas para estudantes de todo o Brasil. Os fundadores têm orçamento limitado e precisam decidir entre manter servidores próprios ou utilizar a AWS.

Com base nos conceitos de CapEx vs. OpEx e nos modelos de implantação de nuvem:

1. Compare as vantagens e desvantagens de cada modelo (on-premises vs. nuvem) para esta startup específica.
R:  A vantagem do modelo on-premises é que a startup teria um custo fixo, mas teria não escalabilidade. Enquanto isso no modelo da nuvem, a startup pagaria conforme a demanda e garantiria elasticidade do projeto.


2. Considerando que a startup terá inicialmente 1.000 usuários, mas espera crescer para 100.000 em 2 anos, explique por que a nuvem seria mais adequada.
R: A nuvem é um modelo mais eficiente que graças a sua elasticidade garante que o poder computacional seja suficiente para a demanda crescente do projeto ao longo dos próximos 2 anos. 

3. Considerando que a startup terá que armazenar vídeos (arquivos grandes), qual serviço AWS seria mais adequado e por quê?)** para respostas online
R: O serviço mais adequado é o S3, já que ele permite armazenar uma quantidade praticamente ilimitada de dados e garante durabilidade e disponibilidade.