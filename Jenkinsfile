pipeline {

    agent  {
        kubernetes {
            defaultContainer 'node-tool'
            yamlFile 'agent-node.yaml'

        }
    }

    stages  {
        stage("CI - Activacion de pnpm"){
            steps{

                sh 'corepack enable'
                sh 'node  --version'
                sh 'pnpm  --version'

            }
        }
        stage("Segundo paso"){
            steps{
                sh 'echo "saludos desde el terminal en mi segundo stage de jenkis."'
                sh 'echo "saludos otra vez desde el terminal en mi segundo stage de jenkis."'
            }
        }
        stage("Tercer paso"){
            steps{
                container("node-tool"){
                    sh 'node -v'
                }               
                
            }
        }
    }

}