pipeline {
    agent any

    triggers {
        // Déclenche le pipeline lorsqu'un webhook GitHub est reçu
        githubPush()
    }

    environment {
        // Exemple de variables d'environnement (modifiables selon ton projet)
        BRANCH_NAME = "${env.GIT_BRANCH}"
        BUILD_DIR = "build"
    }

    stages {

        stage('📥 Checkout Code') {
            steps {
                echo "Récupération du code source depuis GitHub..."
                // Clone automatiquement le dépôt lié au job Jenkins
                checkout scm
            }
        }

        stage('🧹 Clean Workspace') {
            steps {
                echo "Nettoyage de l’espace de travail..."
                deleteDir() // Supprime les anciens fichiers pour éviter les conflits
            }
        }

        stage('⚙️ Build') {
            steps {
                echo "Compilation du projet..."
                // Exemple pour un projet Java/Maven
                sh 'mvn clean compile'
                // Exemple pour un projet Node.js :
                // sh 'npm install'
            }
        }

        stage('🧪 Tests') {
            steps {
                echo "Exécution des tests..."
                // Exemple pour un projet Java/Maven
                sh 'mvn test'
                // Exemple Node.js :
                // sh 'npm test'
            }
        }

        stage('📦 Package / Build Artifact') {
            steps {
                echo "Création de l’artifact (fichier compilé)..."
                sh 'mvn package'
                // ou : sh 'npm run build'
            }
        }

        stage('🚀 Deploy (Optionnel)') {
            when {
                branch 'main' // déploie seulement si c’est la branche main
            }
            steps {
                echo "Déploiement de la dernière version..."
                // Exemple fictif : déploiement vers un serveur distant
                // sh 'scp target/myapp.jar user@server:/var/www/app/'
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline exécuté avec succès sur la branche ${BRANCH_NAME}."
        }
        failure {
            echo "❌ Échec du pipeline sur la branche ${BRANCH_NAME}."
        }
        always {
            echo "🔔 Fin du pipeline — nettoyage ou notifications possibles ici."
        }
    }
}

