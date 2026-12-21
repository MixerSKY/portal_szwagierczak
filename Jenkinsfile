// Potok deklaratywny portal_szwagierczak (Część 2 projektu)
// Ścieżka TEST: walidacja -> paczka -> wdrożenie TEST -> test -> archiwizacja paczki
// Ścieżka PROD: pobranie paczki z budowania WERSJA -> input -> wdrożenie PROD -> test

def IP_TEST = '10.0.10.103'
def IP_PROD = '10.0.10.104'

// Test po wdrożeniu wg wspólnych kryteriów (z kilkoma ponowieniami)
def testPortalu(String ip, String srodowisko, String build) {
    retry(5) {
        sleep 3
        sh """
            set -e
            curl -fsS --max-time 5 http://${ip}/ | grep -q 'Szwagierczak'
            test "\$(curl -fsS --max-time 5 http://${ip}/health | tr -d '[:space:]')" = OK
            curl -fsS --max-time 5 http://${ip}/version.json | grep -Eq '"build": *"${build}"'
            curl -fsS --max-time 5 http://${ip}/srodowisko.json | grep -Eq '"srodowisko": *"${srodowisko}"'
            echo "TEST OK: ${srodowisko} (${ip}) - / 200, /health OK, build=${build}"
        """
    }
}

pipeline {
    agent { label 'agent_szwagierczak' }

    options {
        disableConcurrentBuilds()
        copyArtifactPermission('portal_szwagierczak')
        buildDiscarder(logRotator(numToKeepStr: '50'))
    }

    parameters {
        choice(name: 'SRODOWISKO', choices: ['TEST', 'PROD'], description: 'Środowisko docelowe (domyślnie TEST)')
        string(name: 'WERSJA', defaultValue: '', description: 'Numer budowania, którego paczka ma trafić na PROD (dotyczy tylko PROD)')
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        // ===== Ścieżka TEST =====
        stage('Walidacja') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                sh 'ansible-galaxy collection install -r requirements.yml > /dev/null'
                sh 'ansible-playbook wdrozenie_portalu.yml --syntax-check'
                sh 'ansible-lint wdrozenie_portalu.yml'
            }
        }
        stage('Przygotowanie paczki') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                sh '''
                    KOMMIT=$(git rev-parse --short HEAD)
                    printf '{\\n  "build": "%s",\\n  "commit": "%s",\\n  "data": "%s"\\n}\\n' \
                        "$BUILD_NUMBER" "$KOMMIT" "$(date -Iseconds)" > strona/version.json
                    cat strona/version.json
                    tar czf paczka.tgz strona zadania wdrozenie_portalu.yml inventory.yml ansible.cfg requirements.yml
                '''
            }
        }
        stage('Wdrożenie TEST') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                ansiblePlaybook(playbook: 'wdrozenie_portalu.yml', inventory: 'inventory.yml', limit: 'test',
                                credentialsId: 'deploy-ssh', colorized: false)
            }
        }
        stage('Test TEST') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                script { testPortalu(IP_TEST, 'TEST', env.BUILD_NUMBER) }
            }
        }
        stage('Archiwizacja paczki') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                archiveArtifacts artifacts: 'paczka.tgz', fingerprint: true
            }
        }

        // ===== Ścieżka PROD (tylko ręcznie) =====
        stage('Pobranie paczki') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                script {
                    if (!(params.WERSJA ==~ /\d+/)) {
                        error("Przerwanie: parametr WERSJA='${params.WERSJA}' nie jest numerem budowania")
                    }
                    dir('paczka') { deleteDir() }
                    try {
                        copyArtifacts(projectName: env.JOB_NAME, selector: specific(params.WERSJA),
                                      filter: 'paczka.tgz', target: 'paczka')
                    } catch (e) {
                        error("Przerwanie: brak paczki z budowania #${params.WERSJA} (budowanie nieudane lub nie istnieje)")
                    }
                    sh 'tar xzf paczka/paczka.tgz -C paczka && cat paczka/strona/version.json'
                    env.PACZKA_COMMIT = sh(script: "grep -oP '\"commit\": *\"\\K[^\"]+' paczka/strona/version.json", returnStdout: true).trim()
                    env.PACZKA_BUILD = sh(script: "grep -oP '\"build\": *\"\\K[^\"]+' paczka/strona/version.json", returnStdout: true).trim()
                }
            }
        }
        stage('Zatwierdzenie') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                input message: "Wdrożyć na PROD paczkę z budowania #${env.PACZKA_BUILD} (commit ${env.PACZKA_COMMIT})?",
                      ok: 'Wdróż na PROD'
            }
        }
        stage('Wdrożenie PROD') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                dir('paczka') {
                    ansiblePlaybook(playbook: 'wdrozenie_portalu.yml', inventory: 'inventory.yml', limit: 'prod',
                                    credentialsId: 'deploy-ssh', colorized: false)
                }
            }
        }
        stage('Test PROD') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                script { testPortalu(IP_PROD, 'PROD', params.WERSJA) }
            }
        }
    }

    post {
        failure {
            mail to: 'Miki513574003@gmail.com',
                 subject: "Jenkins: NIEUDANY przebieg ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Zadanie: ${env.JOB_NAME}\nNumer budowania: ${env.BUILD_NUMBER}\nParametry: SRODOWISKO=${params.SRODOWISKO}, WERSJA=${params.WERSJA}\nLogi: ${env.BUILD_URL}console\n"
        }
    }
}
