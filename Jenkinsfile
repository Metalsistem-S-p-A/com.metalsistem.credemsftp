pipeline {
    agent {
        label 'master'
    }

    options {
        timestamps()
    }

    parameters {
        booleanParam(name: 'BUILD_DEPS', defaultValue: true,
                     description: 'Builda prima le dipendenze mancanti (in ordine). Deselezionare per buildare solo questo plugin.')
        booleanParam(name: 'FORCE_DEPS', defaultValue: false,
                     description: 'Ribuilda tutte le dipendenze, anche quelle gia presenti.')
    }

    stages {
        // Elenco completo (dirette e indirette) in ordine di build. Una dipendenza
        // si considera presente se nel suo workspace esiste target/p2content.xml
        // (e' quello che i pom leggono tramite ${repos.*}/<plugin>/target).
        stage('Build dependencies') {
            when { expression { params.BUILD_DEPS } }
            steps {
                script {
                    def deps = [
                        'it.idIta.impl.coreUtil',
                        'it.idIta.impl.coreLib1',
                        'it.cnet.impl.payment_term',
                        'it.cnet.impl.letterintent',
                        'it.cnet.impl.LIT_VATJournal',
                        'com.metalsistem.processes',
                        'it.idIta.impl.coreLib2',
                        'org.globalqss.idempiere.LCO.withholdings',
                        'it.cnet.impl.LIT_E_Invoice'
                    ]
                    deps.each { dep ->
                        def present = sh(
                            script: "test -f /var/lib/jenkins/workspace/${dep}/target/p2content.xml",
                            returnStatus: true) == 0
                        if (present && !params.FORCE_DEPS) {
                            echo "Dipendenza presente, salto: ${dep}"
                        } else {
                            echo "Dipendenza da buildare: ${dep}"
                            build job: dep, wait: true
                        }
                    }
                }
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
