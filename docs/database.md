# CampusConnect database model

Source of truth: JPA entity classes. Names below are Java properties. Solid lines represent owning associations. Dotted lines indicate ID references without JPA associations. Optional ends are conservative where constraints are implicit. This is a mapping inventory, not a dump of a deployed database.

45 entities · 39 relationships · 4 join or collection tables

## Relationship map

```mermaid
erDiagram
    AdditionalDocRequest }o--|| Student : student
    AgentCollegeAccess }o--|| Agent : agent
    AgentCollegeAccess }o--|| College : college
    AgentCollegeAccess }o--o{ Location : allowedLocations
    College }o--o| AddmissionManager : admissionManager
    CreditInstallment }o--o| AccountantCredit : credit
    CreditRepayment }o--o| AccountantCredit : credit
    CreditRepayment }o--o| SubAccount : subAccount
    DocRequest }o--|| Student : student
    DocRequest }o--o| College : college
    DocumentReturnRequest |o--|| Student : student
    DocumentReturnRequest }o--|| Agent : agent
    FollowUp }o--|| Task : task
    FundRelease }o--|| Student : student
    FundReleaseConfirmation }o--|| FundRelease : fundRelease
    FundReleaseConfirmation }o--|| Student : student
    LoanLedger }o--o| AccountantCredit : credit
    LoanTimelineEvent }o--o| AccountantCredit : credit
    Message }o--|| Student : student
    Message }o--|| Agent : agent
    Message }o--|| AddmissionManager : admissionManager
    PassbookForAccountantAgent }o--o| SubAccount : subAccount
    PassbookVisaManAccountant }o--o| SubAccount : subAccount
    PaymentTransaction }o--|| RequestMoney : requestMoney
    Student }o--o{ College : collegePreferences
    Student }o--o| College : college
    Student }o--o| AddmissionManager : admissionManager
    Student }o--o| UniversityPerson : universityPerson
    Student }o--o| Agent : agent
    Student }o--o| TelexMan : telexMan
    Student }o--o| VisaMan : visaMan
    Student }o--o| DocPerson : docPerson
    Student }o--o| Accountant : accountant
    StudentStatusHistory }o--o| Student : student
    SubAccountTransaction }o--o| SubAccount : subAccount
    Task }o--o| Student : student
    Task }o--o| Task : parentTask
    TaskHistoryEntry }o--|| Task : task
    UniversityPerson |o--o| College : college
    ActivityLog
    Admin
    BeneficiaryAccount
    CollectionRequest
    CompanyLogo
    FinancialAlert
    News
    Notification
    Session
    SystemSetting
    TaskRule
    User
    VisaPaymentTransaction
```

## Join and collection tables

| Owner | Table | Target |
|---|---|---|
| AgentCollegeAccess.allowedLocations | agent_college_access_locations | Location |
| AgentCollegeAccess.commissionSlabs | agent_college_commission_slabs | CommissionSlab |
| Student.collegePreferences | student_college_preference | College |
| Task.watchers | task_watchers | String |
