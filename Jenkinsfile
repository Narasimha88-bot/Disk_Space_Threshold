pipeline {
    agent none

    stages {
        stage('Disk Space Monitoring') {
            parallel {
                stage('Check slave_node1') {
                    agent { label 'slave_node1' }
                    steps {
                         sh '''
                USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
                if [ "$USAGE" -ge 80 ]; then
                  echo "❌ Disk usage is ${USAGE}% on $(hostname). Critical threshold exceeded." \
                    | mail -s "Disk Alert - slave_node1 (Critical)" nellorenarasimha96@gmail.com
                elif [ "$USAGE" -ge 60 ]; then
                  echo "⚠️ Disk usage is ${USAGE}% on $(hostname). Warning threshold crossed." \
                    | mail -s "Disk Alert - slave_node1 (Warning)" nellorenarasimha96@gmail.com
                else
                  echo "✅ Disk usage is ${USAGE}% on $(hostname). Healthy." \
                    | mail -s "Disk Alert - slave_node1 (Healthy)" nellorenarasimha96@gmail.com
                fi
                '''
                    }
                }
                stage('Check slave_node2') {
                    agent { label 'slave_node2' }
                    steps {
                        sh '''
                        USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
                        if [ "$USAGE" -ge 80 ]; then
                          echo "❌ Disk usage is ${USAGE}% on $(hostname). Critical threshold exceeded." \
                            | mail -s "Disk Alert - slave_node2 (Critical)" nellorenarasimha96@gmail.com
                        elif [ "$USAGE" -ge 60 ]; then
                          echo "⚠️ Disk usage is ${USAGE}% on $(hostname). Warning threshold crossed." \
                            | mail -s "Disk Alert - slave_node2 (Warning)" nellorenarasimha96@gmail.com
                        else
                          echo "✅ Disk usage is ${USAGE}% on $(hostname). Healthy." \
                            | mail -s "Disk Alert - slave_node2 (Healthy)" nellorenarasimha96@gmail.com
                        fi
                        '''
                    }
                }
            }
        }
    }
}