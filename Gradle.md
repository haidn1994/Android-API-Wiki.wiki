# Gradle 옵션

## 자바 버전관리
기본적으로 jack 옵션과 컴파일 옵션으로 관리한다.
### 이렇게 하면 레트로 람다와 한정적인 Java 8 기능을 사용할 수 있다.
<pre><code>
android{...
    jackOptions{
        enabled true
    }
}
compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
</code></pre>
## release와 debug 버전관리
<pre><code>
buildTypes {
        debug {
            signingConfig signingConfigs.release
        }
        release {
            signingConfig signingConfigs.release
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
</code></pre>
release 블록의 옵션을 살펴보자.   
minifyEnabled (용량 최소화 옵션)  
proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro' (코드 난독화 옵션)  
## jks파일등 앱 보안관리
<pre><code>
</code></pre>

## Android Framework complie 옵션으로 관리하기

### design 옵션

### appcompat 옵션

### 

###

## 외부 라이브러리의 간략한 소개 및 링크, 그리고 최신 컴파일 코드

### ButterKnife

### Gradle

### Picasso

### Retrofit

### OKHTTP

### firebase

<pre><code>
android{...
    compile 'com.google.firebase:firebase-core:9.6.1'
    compile 'com.google.firebase:firebase-database:9.6.1'
    compile 'com.google.firebase:firebase-storage:9.6.1'
}
apply plugin: 'com.google.gms.google-services' //반드시 붙여줘야함
buildscript {...
    dependencies{...
        classpath 'com.google.gms:google-services:3.0.0'    
    }
}
</code></pre>

### Geofire

### ReactiveX

### Junit



