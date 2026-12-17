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
        stage("CI - Instalacion de dependencias"){
            steps{
                sh 'pnpm install --frozen-lockfile'
                
            }
        }
        stage("CI - Linting del proyecto"){
            steps{
                sh 'pnpm lint'
               
            }
        }
        stage("CI - Testeo del proyecto"){
            steps{                
                sh 'pnpm test'
                
            }
        }
        stage("CI - Construccion del proyecto"){
            steps{
                sh 'pnpm build'
                
            }
        }
        stage("CI - Construccion de imagenes y delivery"){
            steps{
                    container("buildkit"){
                        sh 'buildctl-daemonless.sh -v'
                        sh '''
                        EXPORT DOCKER_CONFIG=/docker-config/dockerhub
                        
                        buildctl-daemonless.sh build \
                            --frontend dockerfile.v0 \
                            --local context=. \
                            --local dockerfile=. \
                            --output type=image,"name=mpavez1975/curso-contenedores:latest",push=true
                        '''
                    }
            }
        }
    }

}