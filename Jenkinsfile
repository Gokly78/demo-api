// Projet fil rouge : pipeline CI/CD de demo-api (Jenkinsfile déclaratif, job Multibranch)
pipeline {
  agent any

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'joan78/demo-api'          // dépôt Docker Hub
    TRIVY_IMG  = 'aquasec/trivy:0.77.0'
    // IMAGE_TAG = <numéro de build>-<7 premiers caractères du commit>,
    // calculé au stage Checkout (le commit n'est connu qu'après la récupération).
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
    skipDefaultCheckout(true)                // le checkout est fait par le stage dédié
    timestamps()
  }

  stages {
    stage('Checkout') {
      steps {
        script {
          def scmVars = checkout scm         // réutilise la configuration du job
          env.GIT_COMMIT = scmVars.GIT_COMMIT
          env.IMAGE_TAG  = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.take(7)}"
        }
        echo "Branche ${env.BRANCH_NAME} - image ${IMAGE_NAME}:${IMAGE_TAG}"
      }
    }

    stage('Install') {
      agent { docker { image 'node:22-alpine'; reuseNode true } }   // conteneur éphémère, même workspace
      environment { npm_config_cache = "${WORKSPACE}/npm-cache" }
      steps { sh 'npm ci' }
    }

    // Bonus : lint et tests en parallèle (deux conteneurs node:22-alpine éphémères)
    stage('Lint & Tests') {
      environment { npm_config_cache = "${WORKSPACE}/npm-cache" }
      parallel {
        stage('Lint') {
          agent { docker { image 'node:22-alpine'; reuseNode true } }
          steps { sh 'npm run lint' }
        }
        stage('Tests') {
          agent { docker { image 'node:22-alpine'; reuseNode true } }
          environment {
            JEST_JUNIT_OUTPUT_DIR  = 'reports'
            JEST_JUNIT_OUTPUT_NAME = 'junit.xml'
          }
          steps { sh 'npx jest --ci --coverage --reporters=default --reporters=jest-junit' }
          post {
            always { junit allowEmptyResults: false, testResults: 'reports/*.xml' }   // publié même en cas d'échec
          }
        }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build --pull -t "$IMAGE_NAME:$IMAGE_TAG" .'
      }
    }

    stage('Scan sécurité') {
      steps {
        // --exit-code 1 sur CRITICAL : le pipeline échoue si une CVE critique est trouvée
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            "$TRIVY_IMG" image --no-progress --scanners vuln \
            --severity HIGH,CRITICAL --exit-code 0 "$IMAGE_NAME:$IMAGE_TAG"
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            "$TRIVY_IMG" image --no-progress --scanners vuln --skip-db-update \
            --severity CRITICAL --exit-code 1 "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'REG_USER',
                                          passwordVariable: 'REG_PASS')]) {
          sh '''
            echo "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
            docker push "$IMAGE_NAME:$IMAGE_TAG"
            docker tag  "$IMAGE_NAME:$IMAGE_TAG" "$IMAGE_NAME:latest"
            docker push "$IMAGE_NAME:latest"
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette 2>/dev/null || true
          docker run -d --name demo-api-recette --restart unless-stopped \
            -p 3001:3000 -e APP_VERSION="$IMAGE_TAG" "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          for i in 1 2 3 4 5; do
            if docker exec demo-api-recette wget -qO- http://127.0.0.1:3000/health; then
              echo " -> recette OK (essai $i)"; exit 0
            fi
            echo "essai $i : pas encore prêt"; sleep 3
          done
          echo "Smoke test en échec après 5 essais"; exit 1
        '''
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      steps {
        input message: "Déployer ${IMAGE_NAME}:${IMAGE_TAG} en production ?", ok: 'Déployer'
        echo "Déploiement production simulé de ${IMAGE_NAME}:${IMAGE_TAG}"
      }
    }
  }

  post {
    always {
      sh 'docker logout "$REGISTRY" || true'
      cleanWs()
    }
    success { echo "SUCCÈS : ${env.JOB_NAME} #${env.BUILD_NUMBER} (${env.IMAGE_TAG}) est passé." }
    failure { echo "ÉCHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER} a échoué, voir les logs." }
  }
}
