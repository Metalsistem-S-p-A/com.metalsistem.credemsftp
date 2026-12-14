pipeline {
    agent {
        label 'master'
    }

    options {
        timestamps()
    }

    parameters {
        booleanParam(name: 'BUILD_DEPS', defaultValue: true,
                     description: 'Builda prima le dipendenze (in ordine). Deselezionare per buildare solo questo plugin.')
    }

    stages {
        // Elenco completo (dirette e indirette) in ordine di build: i job a monte
        // non rilanciano le proprie dipendenze, quindi ognuno gira una volta sola.
        stage('Build dependencies') {
            when { expression { params.BUILD_DEPS } }
            steps {
                build job: 'it.idIta.impl.coreUtil', wait: true
                build job: 'it.idIta.impl.coreLib1', wait: true
                build job: 'it.cnet.impl.payment_term', wait: true
                build job: 'it.cnet.impl.letterintent', wait: true
                build job: 'it.cnet.impl.LIT_VATJournal', wait: true
                build job: 'com.metalsistem.processes', wait: true
                build job: 'it.idIta.impl.coreLib2', wait: true
                build job: 'org.globalqss.idempiere.LCO.withholdings', wait: true
                build job: 'it.cnet.impl.LIT_E_Invoice', wait: true
            }
        }

        stage('Build') {
            steps {
                sh '''
                    mvn clean verify
            '''
            }
        }
    }
}
