pipeline {
  agent any

  environment {
    AWS_REGION   = 'ap-south-1'    // or use Jenkins credentials
    S3_BUCKET    = 'my-codedeploy-artifacts-bucket'
    APP_NAME     = 'fitness-website-app'
    DEPLOY_GRP   = 'fitness-website-deploy-group'
    APP_ENV      = 'prod'
    ARTIFACT     = 'artifact-1.zip'
    ECR_ACCOUNT  = ''
    ECR_REPO     = 'fitness-website'
    IMAGE_TAG    = "${env.BUILD_NUMBER}"
  }

  options {
    timestamps()
    skipDefaultCheckout(true)
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Package Static Artifact') {
      steps {
        sh '''
          set -e
          rm -f ${ARTIFACT}
          zip -r ${ARTIFACT} fitness-website-template -x "**/.git/**" "**/.github/**" "**/node_modules/**" "**/.DS_Store"
          ls -lh ${ARTIFACT}
        '''
        archiveArtifacts artifacts: "${ARTIFACT}", fingerprint: true, onlyIfSuccessful: true
      }
    }

    stage('Upload to S3') {
      steps {
        sh '''
          set -e
          aws s3 cp ${ARTIFACT} s3://${S3_BUCKET}/${APP_NAME}/${APP_ENV}/${ARTIFACT} --region ${AWS_REGION}
        '''
      }
    }

    stage('Trigger CodeDeploy') {
      steps {
        sh '''
          set -e
          aws deploy create-deployment             --application-name ${APP_NAME}             --deployment-group-name ${DEPLOY_GRP}             --s3-location bucket=${S3_BUCKET},bundleType=zip,key=${APP_NAME}/${APP_ENV}/${ARTIFACT}             --region ${AWS_REGION}
        '''
      }
    }
  }

  post {
    always { sh 'echo "Done: $(date)"' }
  }
}
