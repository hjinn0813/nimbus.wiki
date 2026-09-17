## 트러블슈팅: GitHub Actions CI 도입 이후 CRA → Vite 마이그레이션 과정에서 발생한 환경 및 설정 충돌

### 문제

프로젝트의 코드 품질을 자동으로 검증하기 위해 GitHub Actions 기반 CI를 먼저 도입한 후, 기존 CRA(Create React App) 환경을 Vite로 마이그레이션했다.

하지만 CI 환경에는 기존 CRA 기반의 ESLint 및 빌드 설정이 남아 있었고, Vite는 ESM 기반의 새로운 설정 구조와 다른 환경변수 접근 방식 등을 사용하기 때문에 마이그레이션 이후 여러 설정 간 충돌이 연쇄적으로 발생했다. 특히 로컬 개발 환경에서는 정상적으로 동작하더라도 GitHub Actions와 Vercel의 빌드 환경에서 다른 에러가 발생하면서, 단순히 하나의 설정만 수정해서 해결할 수 없는 상황이었다.

주요하게 발생한 문제는 다음과 같다.

1. **ESLint 설정 파일 인식 실패**
   * CRA에서 사용하던 기존 ESLint 환경과 Vite 마이그레이션 이후의 설정이 맞지 않아 GitHub Actions에서 ESLint 설정 파일을 찾지 못하는 문제가 발생했다.
   * 이후 ESLint Flat Config 방식으로 설정 구조를 변경하는 과정에서도 ESLint 버전과 config 구조 사이의 호환성 문제가 추가로 발생했다.

2. **ESLint 버전 및 플러그인 간 의존성 충돌**
   * ESLint 최신 버전을 적용하는 과정에서 `eslint-plugin-react` 등 기존 플러그인의 peer dependency 범위와 충돌했다.
   * 무조건 최신 버전을 적용하기보다 프로젝트에서 사용하는 플러그인과의 호환성을 확인하여 ESLint 버전을 조정할 필요가 있었다.

3. **ESM / CommonJS 모듈 시스템 충돌**
   * Vite 환경에 맞춰 프로젝트를 ESM 방식으로 구성하면서 `package.json`에 `"type": "module"`을 적용했다.
   * 이 과정에서 기존 `postcss.config.js`, `tailwind.config.js`가 CommonJS의 `module.exports` 방식을 사용하고 있어 Vercel 빌드 환경에서 `module is not defined in ES module scope` 오류가 발생했다.
   * 설정 파일의 확장자를 `.cjs`로 변경하여 CommonJS 방식으로 명시적으로 처리했다.

4. **Vite 환경변수 타입 오류**
   * CRA에서 사용하던 환경변수 접근 방식과 Vite의 `import.meta.env` 방식이 달라지면서 TypeScript에서 `ImportMeta`에 `env` 속성이 존재하지 않는다는 오류가 발생했다.
   * Vite에서 제공하는 `vite/client` 타입을 TypeScript 설정에 추가하여 Vite 환경변수 타입을 인식하도록 수정했다.

5. **Vercel Output Directory 설정 불일치**
   * CRA는 기본적으로 `build` 디렉터리를 생성하지만 Vite는 `dist` 디렉터리를 생성한다.
   * Vite 빌드 자체는 정상적으로 완료되었지만 Vercel이 기존 CRA 설정에 따라 `build` 디렉터리를 찾으면서 배포가 실패했다.
   * Vercel 프로젝트의 Framework 설정을 Create React App에서 Vite로 변경하여 빌드 및 Output Directory 설정을 Vite 환경에 맞게 수정했다.

#
### 해결 과정

1. **GitHub Actions CI에서 최초 오류 확인**
   - CRA → Vite 마이그레이션 이후 GitHub Actions에서 ESLint 설정 파일을 찾지 못하는 오류가 발생한 것을 확인했다. 기존 CRA 환경에서 사용하던 ESLint 설정과 현재 Vite 프로젝트의 설정 구조가 맞지 않는다는 점을 파악했다.

2. **ESLint 설정 구조를 Flat Config 방식으로 전환**
   - Flat Config 구조로 전환하고 TypeScript, React, React Hooks 관련 플러그인을 프로젝트 환경에 맞게 직접 구성했다. 이 과정에서 ESLint 버전과 각 플러그인의 peer dependency 범위를 확인하여 서로 호환되는 버전 조합으로 조정했다.

3. **프로젝트의 ESM 환경과 기존 CommonJS 설정 충돌 해결**
   - Vite 프로젝트의 모듈 시스템을 ESM으로 구성하면서 `"type": "module"`을 적용했다. 이후 CommonJS 방식으로 작성된 `postcss.config.js`, `tailwind.config.js`에서 `module is not defined in ES module scope` 오류가 발생하는 것을 확인했다. 해당 설정 파일을 .cjs 확장자로 변경하여 CommonJS 모듈로 명시적으로 처리했다.

4. **Vite 환경변수에 대한 TypeScript 타입 설정 수정**
   - 기존 CRA 환경에서 사용하던 환경변수 접근 방식이 Vite에서는 `import.meta.env` 방식으로 변경되면서 TypeScript 타입 오류가 발생했다. `vite/client` 타입을 TypeScript 설정에 추가하여 Vite에서 제공하는 환경변수 타입을 인식하도록 수정했다.

5. **Vercel의 CRA 기반 배포 설정 수정**
   - Vite 빌드가 정상적으로 완료되었음에도 Vercel 배포 과정에서 build Output Directory를 찾지 못하는 오류가 발생했다. Vite의 기본 빌드 결과물은 `/dist`인데, Vercel 프로젝트의 Framework 설정이 여전히 Create React App으로 되어 있음을 파악했다. Framework 설정을 Vite로 변경하여 Vercel이 Vite의 빌드 및 Output Directory를 사용하도록 수정했다.

6. **로컬 환경에서 CI 및 배포 관련 설정 검증**
   - GitHub Actions에서 발생하는 오류를 그대로 반복해서 확인하기보다 로컬에서 `lint`, `type-check`, `build` 명령을 실행하며 각 설정을 검증했다. 로컬 검증을 통해 Vite 빌드 및 TypeScript 오류를 먼저 확인하고, 이후 GitHub Actions와 Vercel 환경에서 최종적으로 정상 동작하는지 확인했다. 각 단계에서 발생한 오류의 원인을 개별적으로 확인하고 수정하면서 설정 간 의존 관계를 파악했다.

#
### 결과

CRA에서 Vite로의 마이그레이션을 완료하고, GitHub Actions에서 ESLint와 TypeScript 타입 검사를 정상적으로 수행할 수 있도록 CI 환경을 안정화했다. 또한 Vercel의 빌드 및 배포 설정까지 Vite 환경에 맞게 정리하여 **로컬 개발 환경, CI 환경, 배포 환경 간 설정 차이로 발생하던 오류를 해결했다.**

이번 작업을 통해 단순히 프레임워크를 교체하는 것뿐만 아니라, 하나의 마이그레이션이 **빌드 도구, 린터, TypeScript, 모듈 시스템, CSS 빌드 설정, CI, 배포 플랫폼까지 연쇄적으로 영향을 줄 수 있다는 점**을 경험했다. 특히 CI를 먼저 도입한 상태에서 마이그레이션을 진행하면서 각 변경사항이 CI에 즉시 반영되어 문제를 빠르게 발견할 수 있었지만, 동시에 기존 환경과 새로운 환경의 설정 차이로 인해 여러 오류를 단계적으로 해결해야 했다.

이를 통해 이후 프로젝트에서는 기술 스택이나 빌드 환경을 변경할 때 **의존성 및 설정 간 영향 범위를 먼저 파악하고, 로컬 검증 → CI 검증 → 배포 환경 검증의 순서로 변경사항을 확인하는 것**이 중요하다는 점을 학습했다.
