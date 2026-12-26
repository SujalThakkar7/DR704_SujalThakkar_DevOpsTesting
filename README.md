# DR704 – DevOps Testing Project

**Prepared by:** Sujal Thakkar

## 1. Project Overview
Java Selenium automation integrated with JMeter and Jenkins for DevOps testing.

## 2. Prerequisites
- Java JDK
- Maven
- Git
- Jenkins
- JMeter 5.6.3
- Google Chrome

## 3. Setup
https://github.com/SujalThakkar7/DR704_SujalThakkar_AutomationProject.git

## 4. CLI Commands

**Version checks:**
```bash
java -version
mvn -version
```

**JMeter Functional Test,**
**JMeter Load Test,**
**JMeter Spike Test,**
**JMeter Endurance Test &**
**Automation** 

## 5. Browser & Environment
- OS: Windows 11
- Browser: Chrome
- Java: JDK
- Build Tool: Maven
- JMeter: 5.6.3

## 6. Test Plans
- Functional: GET and POST.
- Load: Multiple users.
- Spike: Sudden traffic increase.
- Endurance: 10-minute execution.

## 7. Jenkins
- Freestyle: `DevOps-Testing-Freestyle`
- Pipeline: `DevOps-Testing-Pipeline`
- Stages: Checkout, Validate, Functional Test, Performance Test, Generate Report and Archive Artifacts.

## 8. Reports
- JMeter Report
- Jenkins: Archived Artifacts.

## 9. Assumptions & Limitations
- API: DummyJSON.
- Endurance duration: 10 minutes.
- Results depend on network and system performance.
