Email Alert Setup with Postfix (Ubuntu + Gmail)
1. Install Mail Utilities
bash
sudo apt-get update
sudo apt-get install mailutils -y
2. Configure Postfix Relay
Edit /etc/postfix/main.cf and add the following lines:

Code
relayhost = [smtp.gmail.com]:587
smtp_use_tls = yes
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
3. Add Gmail Credentials
Create /etc/postfix/sasl_passwd:

Code
[smtp.gmail.com]:587 yourgmail@gmail.com:APP_PASSWORD
⚠️ Use a Google App Password, not your normal Gmail password.

Secure and activate:

bash
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
4. Test Email Delivery
bash
echo "Test Email" | mail -s "Test email" yourgmail@gmail.com
Check /var/log/mail.log for status=sent.

5. Jenkins Pipeline Example
groovy
pipeline {
    agent { label 'slave_node1' }

    stages {
        stage('Disk Space Check') {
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
    }
}
