# DE Code Patterns — jBC Templates

## Table of Contents
1. [FT Handoff Routine (<PKG>.DE.FT.DETAILS pattern)](#ft-handoff-routine)
2. [TT Handoff Routine (<PKG>.DE.TT.DETAILS pattern)](#tt-handoff-routine)
3. [Document Data FUNCTION (<PKG>.GET.<DOC><NN> pattern)](#document-data-function)
4. [Event Mapping Table Definition](#event-mapping-table-definition)
5. [Event Mapping Fields Definition](#event-mapping-fields-definition)
6. [Print Interface Carrier](#print-interface-carrier)
7. [Date/Time Formatting](#datetime-formatting)
8. [Language Resolution for Currency Names](#language-resolution-for-currency-names)
9. [TELLER Denominations](#9-teller-denominations-document-functions)

---

## FT Handoff Routine

Full template for a new FT-based handoff. Replace `<APP>` with your application name.

```jBC
$PACKAGE <PKG>.LocalDevelopments
SUBROUTINE <PKG>.DE.<APP>.DETAILS

    $USING EB.API
    $USING EB.DataAccess
    $USING EB.SystemTables
    $USING ST.Customer
    $USING FT.Contract
    $USING DE.API
    $USING AC.AccountOpening
    $USING ST.CurrencyConfig
    $USING ST.Config
    $USING FT.Config
    $USING EB.LocalReferences

    ftTransactionType = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.TransactionType)
    mappingRecord = <PKG>.LocalDevelopments.<Pkg>DeEventMapping.Read(ftTransactionType, mappingError)

    IF mappingRecord NE "" THEN
        GOSUB PREP
        GOSUB GET.DR.SIDE
        GOSUB GET.CR.SIDE
        GOSUB UPDATE.DR.HANDOFF.REC
        GOSUB UPDATE.CR.HANDOFF.REC
    END

RETURN

PREP:

    ftTxnTypeRecord = FT.Config.TxnTypeCondition.Read(ftTransactionType, ftTxnTypeError)

    debitCurrency  = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DebitCurrency)
    creditCurrency = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.CreditCurrency)

    debitCurrencyRecord   = ST.CurrencyConfig.Currency.Read(debitCurrency,  drCcyError)
    debitCurrencyNameEn   = debitCurrencyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,1>
    debitCurrencyNameAr   = debitCurrencyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,2>

    creditCurrencyRecord  = ST.CurrencyConfig.Currency.Read(creditCurrency, crCcyError)
    creditCurrencyNameEn  = creditCurrencyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,1>
    creditCurrencyNameAr  = creditCurrencyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,2>

    ftId       = EB.SystemTables.getIdNew()
    department = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DeptCode)
    company    = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.CoCode)
    debitAccount  = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DebitAcctNo)
    creditAccount = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.CreditAcctNo)

    ;* DATE.TIME is multi-value; <1,1> = YYMMDDHHMM. Use the transaction's own
    ;* date/time - never the server clock (DATE()/TIME()).
    dateTime  = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DateTime)<1,1>
    primeDate = '20':dateTime[1,2]:'-':dateTime[3,2]:'-':dateTime[5,2]
    hour      = dateTime[7,2]
    minute    = dateTime[9,2]

    debitValueDate  = primeDate:" ":hour:':':minute
    creditValueDate = primeDate:" ":hour:':':minute

    debitAmount  = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DebitAmount)
    creditAmount = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.CreditAmount)

    totalCommissionAmount = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.TotalChargeAmount)
    IF totalCommissionAmount EQ "" THEN totalCommissionAmount = "0"
    totalCommissionAmount = totalCommissionAmount[4, LEN(totalCommissionAmount)]
    totalCommissionAmount = FMTS(totalCommissionAmount, ",")

    amountDebited  = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.AmountDebited)
    amountCredited = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.AmountCredited)
    amountDebited  = amountDebited[4,  LEN(amountDebited)]  ; amountDebited  = FMTS(amountDebited,  ",")
    amountCredited = amountCredited[4, LEN(amountCredited)] ; amountCredited = FMTS(amountCredited, ",")

    localCurrency = EB.SystemTables.getLccy()

    EB.LocalReferences.GetLocRef('FUNDS.TRANSFER','ENTRY.NO',   EntryNoPos)
    EB.LocalReferences.GetLocRef('FUNDS.TRANSFER','ENTRY.OP',   EntryOpPos)
    EB.LocalReferences.GetLocRef('FUNDS.TRANSFER','ENTRY.CONF', EntryConfPos)
    entryNo   = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.LocalRef)<1,EntryNoPos>
    entryOp   = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.LocalRef)<1,EntryOpPos>
    entryConf = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.LocalRef)<1,EntryConfPos>

RETURN

GET.DR.SIDE:

    debitAccountRecord   = AC.AccountOpening.Account.Read(debitAccount, drAcError)
    debitAccountCategory = debitAccountRecord<AC.AccountOpening.Account.Category>
    debitAccountName     = debitAccountRecord<AC.AccountOpening.Account.AccountTitleOne>
    availableDrBalance   = debitAccountRecord<AC.AccountOpening.Account.WorkingBalance>
    debitAccountBalance  = FMTS(availableDrBalance, ",")
    debitCustomerId      = debitAccountRecord<AC.AccountOpening.Account.Customer>

    debitCustomerRecord   = ST.Customer.Customer.Read(debitCustomerId, drCuError)
    debitCustomerLanguage = debitCustomerRecord<ST.Customer.Customer.EbCusLanguage>
    debitCustomerCompany  = debitCustomerRecord<ST.Customer.Customer.EbCusCoCode>

    BEGIN CASE
        CASE debitCustomerLanguage EQ '1' ; debitCurrency = debitCurrencyNameEn
        CASE debitCustomerLanguage EQ '2' ; debitCurrency = debitCurrencyNameAr
    END CASE

    BEGIN CASE
        CASE debitCustomerLanguage EQ '1' ; drDescription = ftTxnTypeRecord<FT.Config.TxnTypeCondition.FtSixDescription><1,1>
        CASE debitCustomerLanguage EQ '2' ; drDescription = ftTxnTypeRecord<FT.Config.TxnTypeCondition.FtSixDescription><1,2>
    END CASE

RETURN

GET.CR.SIDE:

    creditAccountRecord   = AC.AccountOpening.Account.Read(creditAccount, crAcError)
    creditAccountCategory = creditAccountRecord<AC.AccountOpening.Account.Category>
    creditAccountName     = creditAccountRecord<AC.AccountOpening.Account.AccountTitleOne>
    availableCrBalance    = creditAccountRecord<AC.AccountOpening.Account.WorkingBalance>
    creditAccountBalance  = FMTS(availableCrBalance, ",")
    creditCustomerId      = creditAccountRecord<AC.AccountOpening.Account.Customer>

    creditCustomerRecord   = ST.Customer.Customer.Read(creditCustomerId, crCuError)
    creditCustomerLanguage = creditCustomerRecord<ST.Customer.Customer.EbCusLanguage>
    creditCustomerCompany  = creditCustomerRecord<ST.Customer.Customer.EbCusCoCode>

    BEGIN CASE
        CASE creditCustomerLanguage EQ '1' ; creditCurrency = creditCurrencyNameEn
        CASE creditCustomerLanguage EQ '2' ; creditCurrency = creditCurrencyNameAr
    END CASE

    BEGIN CASE
        CASE creditCustomerLanguage EQ '1' ; crDescription = ftTxnTypeRecord<FT.Config.TxnTypeCondition.FtSixDescription><1,1>
        CASE creditCustomerLanguage EQ '2' ; crDescription = ftTxnTypeRecord<FT.Config.TxnTypeCondition.FtSixDescription><1,2>
    END CASE

RETURN

UPDATE.DR.HANDOFF.REC:

    DrMappingKeys = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1DrDeMapping>

    IF DrMappingKeys NE "" THEN
        numOfDrMapping = DCOUNT(DrMappingKeys, @VM)

        FOR JJ = 1 TO numOfDrMapping

            DrCategory      = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1DrCategory><1,JJ>
            debitDocCode    = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1DrDocCode><1,JJ>
            debitUserRef    = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1DrUserRef><1,JJ>
            debitParamCode  = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1DrParamCode><1,JJ>

            categoryOk = @FALSE
            IF DrCategory EQ '' THEN
                categoryOk = @TRUE
            END ELSE
                LOCATE debitAccountCategory IN DrCategory<1,1,1> SETTING catPos THEN categoryOk = @TRUE
            END
            IF categoryOk THEN

                DrArray.5 = ""
                DrArray.5<1>  = ftId
                DrArray.5<2>  = company
                DrArray.5<3>  = department
                DrArray.5<4>  = debitCustomerId
                DrArray.5<6>  = debitCustomerLanguage
                DrArray.5<8>  = debitCustomerCompany
                DrArray.5<10> = debitAccountBalance
                DrArray.5<12> = debitAccount
                DrArray.5<14> = '-':FMTS(debitAmount, ",")
                DrArray.5<16> = debitValueDate
                DrArray.5<18> = debitCurrency
                DrArray.5<20> = totalCommissionAmount
                DrArray.5<22> = '-':amountDebited
                DrArray.5<23> = drDescription
                DrArray.5<24> = entryNo
                DrArray.5<25> = entryOp
                DrArray.5<26> = entryConf
                DrArray.5<27> = debitAccountName
                DrArray.5<28> = debitDocCode
                DrArray.5<29> = debitUserRef
                DrArray.5<30> = debitParamCode

                DrRec1 = "" ; DrRec2 = "" ; DrRec3 = "" ; DrRec4 = ""
                DrRec5 = DrArray.5
                DrRec6 = "" ; DrRec7 = "" ; DrRec8 = "" ; DrRec9 = ""
                DrVKey   = ""
                DrMapKey = DrMappingKeys<1,JJ>
                DrErrMsg = ""

                DE.API.ApplicationHandoff(DrRec1,DrRec2,DrRec3,DrRec4,DrRec5,DrRec6,DrRec7,DrRec8,DrRec9, DrMapKey,DrVKey,DrErrMsg)

                deliveryRef = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DeliveryOutref)
                IF deliveryRef EQ "" THEN
                    deliveryRef = DrVKey
                ELSE
                    deliveryRef<1,-1> = DrVKey
                END
                EB.SystemTables.setRNew(FT.Contract.FundsTransfer.DeliveryOutref, deliveryRef)

            END

        NEXT JJ
    END

RETURN

UPDATE.CR.HANDOFF.REC:

    CrMappingKeys = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1CrDeMapping>

    IF CrMappingKeys NE "" THEN
        numOfCrMapping = DCOUNT(CrMappingKeys, @VM)

        FOR KK = 1 TO numOfCrMapping

            CrCategory      = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1CrCategory><1,KK>
            creditDocCode   = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1CrDocCode><1,KK>
            creditUserRef   = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1CrUserRef><1,KK>
            creditParamCode = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>\1CrParamCode><1,KK>

            categoryOk = @FALSE
            IF CrCategory EQ '' THEN
                categoryOk = @TRUE
            END ELSE
                LOCATE creditAccountCategory IN CrCategory<1,1,1> SETTING catPos THEN categoryOk = @TRUE
            END
            IF categoryOk THEN

                CrArray.5 = ""
                CrArray.5<1>  = ftId
                CrArray.5<2>  = company
                CrArray.5<3>  = department
                CrArray.5<5>  = creditCustomerId
                CrArray.5<7>  = creditCustomerLanguage
                CrArray.5<9>  = creditCustomerCompany
                CrArray.5<11> = creditAccountBalance
                CrArray.5<13> = creditAccount
                CrArray.5<15> = '+':FMTS(creditAmount, ",")
                CrArray.5<17> = creditValueDate
                CrArray.5<19> = creditCurrency
                CrArray.5<20> = totalCommissionAmount
                CrArray.5<21> = '+':amountCredited
                CrArray.5<22> = crDescription
                CrArray.5<24> = entryNo
                CrArray.5<25> = entryOp
                CrArray.5<26> = entryConf
                CrArray.5<27> = creditAccountName
                CrArray.5<28> = creditDocCode
                CrArray.5<29> = creditUserRef
                CrArray.5<30> = creditParamCode

                CrRec1 = "" ; CrRec2 = "" ; CrRec3 = "" ; CrRec4 = ""
                CrRec5 = CrArray.5
                CrRec6 = "" ; CrRec7 = "" ; CrRec8 = "" ; CrRec9 = ""
                CrVKey   = ""
                CrMapKey = CrMappingKeys<1,KK>
                CrErrMsg = ""

                DE.API.ApplicationHandoff(CrRec1,CrRec2,CrRec3,CrRec4,CrRec5,CrRec6,CrRec7,CrRec8,CrRec9, CrMapKey,CrVKey,CrErrMsg)

                deliveryRef = EB.SystemTables.getRNew(FT.Contract.FundsTransfer.DeliveryOutref)
                IF deliveryRef EQ "" THEN
                    deliveryRef = CrVKey
                ELSE
                    deliveryRef<1,-1> = CrVKey
                END
                EB.SystemTables.setRNew(FT.Contract.FundsTransfer.DeliveryOutref, deliveryRef)

            END

        NEXT KK
    END

RETURN

END
```

---

## TT Handoff Routine

Two sides (`SIDE.1` = account 1, `SIDE.2` = account 2) against the DR / CR lists of the event mapping.
Positions per [de-arrays.md](de-arrays.md).

```jBC
$PACKAGE <PKG>.LocalDevelopments
SUBROUTINE <PKG>.DE.TT.DETAILS

    $USING EB.SystemTables
    $USING EB.API
    $USING TT.Contract
    $USING AC.AccountOpening
    $USING ST.Customer
    $USING ST.CurrencyConfig
    $USING DE.API

    ttTxnType = EB.SystemTables.getRNew(TT.Contract.Teller.TeTransactionCode)
    mappingRecord = <PKG>.LocalDevelopments.<Pkg>DeEventMapping.Read(ttTxnType, mapError)
    IF mappingRecord EQ '' THEN RETURN

    GOSUB PREP
    sideNo = 1 ; GOSUB GET.SIDE ; GOSUB HANDOFF.SIDE
    sideNo = 2 ; GOSUB GET.SIDE ; GOSUB HANDOFF.SIDE
RETURN

PREP:
    ttId       = EB.SystemTables.getIdNew()
    txnCompany = EB.SystemTables.getRNew(TT.Contract.Teller.TeCoCode)
    department = EB.SystemTables.getRNew(TT.Contract.Teller.TeDeptCode)
    dateTime   = EB.SystemTables.getRNew(TT.Contract.Teller.TeDateTime)<1,1>      ;* YYMMDDHHMM
    valueDate  = '20':dateTime[1,2]:'-':dateTime[3,2]:'-':dateTime[5,2]:' ':dateTime[7,2]:':':dateTime[9,2]
    chargeAmountLcy = EB.SystemTables.getRNew(TT.Contract.Teller.TeChrgAmtLocal)
    IF chargeAmountLcy EQ '' THEN chargeAmountLcy = 0
    chargeAmountLcy    = FMTS(chargeAmountLcy, ',')
    newCustomerBalance = FMTS(EB.SystemTables.getRNew(TT.Contract.Teller.TeNewCustBal), ',')
    account1 = EB.SystemTables.getRNew(TT.Contract.Teller.TeAccountOne)
    account2 = EB.SystemTables.getRNew(TT.Contract.Teller.TeAccountTwo)
    Arr = ''                               ;* common part, same for both sides
RETURN

GET.SIDE:
    IF sideNo EQ 1 THEN
        account  = account1
        amount   = EB.SystemTables.getRNew(TT.Contract.Teller.TeAmountLocalOne)
        ccy      = EB.SystemTables.getRNew(TT.Contract.Teller.TeCurrencyOne)
        customer = EB.SystemTables.getRNew(TT.Contract.Teller.TeCustomerOne)
        narr     = EB.SystemTables.getRNew(TT.Contract.Teller.TeNarrativeOne)
        expDate  = EB.SystemTables.getRNew(TT.Contract.Teller.TeExposureDateOne)
    END ELSE
        account  = account2
        amount   = EB.SystemTables.getRNew(TT.Contract.Teller.TeAmountLocalTwo)
        ccy      = EB.SystemTables.getRNew(TT.Contract.Teller.TeCurrencyTwo)      ;* read ccy 2, not ccy 1
        customer = EB.SystemTables.getRNew(TT.Contract.Teller.TeCustomerTwo)
        narr     = EB.SystemTables.getRNew(TT.Contract.Teller.TeNarrativeTwo)
        expDate  = EB.SystemTables.getRNew(TT.Contract.Teller.TeExposureDateTwo)
    END
    accountRecord = AC.AccountOpening.Account.Read(account, acErr)
    category      = accountRecord<AC.AccountOpening.Account.Category>             ;* till cash = 10001

    customerRecord = ST.Customer.Customer.Read(customer, cuErr)
    custCompany    = customerRecord<ST.Customer.Customer.EbCusCoCode>
    custLanguage   = customerRecord<ST.Customer.Customer.EbCusLanguage>
    ;* No customer on this side (till transfer, internal account): default company and language
    IF custCompany  EQ '' THEN custCompany  = txnCompany
    IF custLanguage EQ '' THEN custLanguage = EB.SystemTables.getLngg()

    ccyRecord = ST.CurrencyConfig.Currency.Read(ccy, ccyErr)
    ccyName   = ccyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,custLanguage>
    IF ccyName EQ '' THEN ccyName = ccyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,1>

    ;* side-specific positions (odd = side 1, even = side 2 where the layout pairs them)
    p = sideNo - 1
    Arr<2>      = account1 ; Arr<3> = account2
    Arr<4 + p>  = FMTS(amount, ',')
    Arr<6 + p>  = ccyName
    Arr<8 + p>  = customer
    Arr<10 + p> = expDate
    Arr<12 + p> = valueDate
    Arr<16 + p> = narr
    Arr<18 + p> = custCompany
    Arr<22 + p> = custLanguage
RETURN

HANDOFF.SIDE:
    IF sideNo EQ 1 THEN sfx = 'Dr' ELSE sfx = 'Cr'
    IF sideNo EQ 1 THEN
        mapKeys = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HDrDeMapping>
    END ELSE
        mapKeys = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HCrDeMapping>
    END
    FOR kk = 1 TO DCOUNT(mapKeys, @VM)
        IF sideNo EQ 1 THEN
            catList = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HDrCategory, kk>
            docCode = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HDrDocCode, kk>
            userRef = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HDrUserRef, kk>
            parCode = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HDrParamCode, kk>
        END ELSE
            catList = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HCrCategory, kk>
            docCode = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HCrDocCode, kk>
            userRef = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HCrUserRef, kk>
            parCode = mappingRecord<<PKG>.LocalDevelopments.<Pkg>DeEventMapping.<Pkg>HCrParamCode, kk>
        END
        categoryOk = @FALSE
        IF catList EQ '' THEN
            categoryOk = @TRUE
        END ELSE
            LOCATE category IN catList<1,1,1> SETTING catPos THEN categoryOk = @TRUE
        END
        IF NOT(categoryOk) THEN CONTINUE

        Array.5 = Arr
        Array.5<1>  = ttId
        Array.5<20> = department
        Array.5<21> = txnCompany
        Array.5<24> = chargeAmountLcy
        Array.5<25> = newCustomerBalance
        Array.5<28> = docCode
        Array.5<29> = userRef
        Array.5<30> = parCode
        ;* if the DE.MAPPING customer position is empty, put the configured default customer there

        R1 = '' ; R2 = '' ; R3 = '' ; R4 = '' ; R6 = '' ; R7 = '' ; R8 = '' ; R9 = ''
        vKey = '' ; errMsg = '' ; mapKey = mapKeys<1,kk>
        DE.API.ApplicationHandoff(R1, R2, R3, R4, Array.5, R6, R7, R8, R9, mapKey, vKey, errMsg)
        ;* log vKey / errMsg (EB.Logging) - do not CRT in production code
    NEXT kk
RETURN

END
```

Differences from FT:
- Transaction type: `TeTransactionCode`; sides are account 1 / account 2, not debit / credit accounts.
- Both sides carry the full layout (both accounts, amounts, customers), the side-specific values in
  the odd/even pair positions.
- No `EB.LocalReferences` entry numbers; charge and new customer balance come from TT fields.
- Language-indexed currency name: `EbCurCcyName<1,language>` (falls back to `<1,1>`).

---

## Document Data FUNCTION

Template for a REST endpoint that provides document data to Docupilot.

```jBC
$PACKAGE <PKG>.LocalDevelopments
*
* Implementation of <PKG>.LocalDevelopments.get<Name>
*
* <inputParam>(IN) : <description>
*
FUNCTION <PKG>.GET.<CATEGORY><NN>.<NAME>(<inputParam>)

    $USING EB.SystemTables
    $USING EB.API
    $USING EB.DataAccess
    $USING FT.Contract          ;* or AA.Contract / TT.Contract etc.
    $USING AC.AccountOpening
    $USING EB.LocalReferences
    $USING EB.Security
    $USING DE.Outward

    IF <PKG>.LocalDevelopments.getinitialised() NE 'Y' THEN
        <PKG>.LocalDevelopments.initialise<Component>()
    END

    GOSUB PREP

RETURN outRecord

PREP:

    ;* Read live record, fall back to history
    srcRecord = <Application>.<Table>.Read(<inputParam>, readError)
    IF srcRecord EQ "" THEN
        srcRecord = <Application>.<Table>.ReadHis(<inputParam>:';1', readError)
    END

    IF srcRecord NE "" THEN

        ;* Extract and format fields
        dateTime = srcRecord<FT.Contract.FundsTransfer.DateTime><1,1>   ;* YYMMDDHHMM
        formattedDate = '20':dateTime[1,2]:'-':dateTime[3,2]:'-':dateTime[5,2]:' ':dateTime[7,2]:':':dateTime[9,2]

        ;* Amount handling
        rawAmount  = srcRecord<FT.Contract.FundsTransfer.AmountDebited>
        amount     = rawAmount[4, LEN(rawAmount)]
        currency   = rawAmount[1,3]

        ;* Amount in words (Arabic)
        DE.Outward.OPrintWords(amount:'*':currency, amountWords, 'AR', LineLength, NoOfLines, ErrMsg)
        CHANGE '*' TO ' ' IN amountWords

    END

    ;* Build output record using component struct equates
    outRecord = ""
    outRecord<<PKG>.LocalDevelopments.<docStruct>.<field1>> = <value1>
    outRecord<<PKG>.LocalDevelopments.<docStruct>.<field2>> = <value2>
    ;* ... add all required fields

RETURN
```

---

## Event Mapping Table Definition

```jBC
$PACKAGE <PKG>.LocalDevelopments
SUBROUTINE <PKG>.DE.EVENT.MAPPING

    $USING EB.SystemTables
    $USING EB.API
    $USING EB.Template

    EB.Template.setTableName('<PKG>.DE.EVENT.MAPPING')
    EB.Template.setTableTitle('Link Events to DE')
    EB.Template.setTableStereotype('H')
    EB.Template.setTableProduct('EB')
    EB.Template.setTableSubproduct('')
    EB.Template.setTableClassification('INT')
    EB.Template.setTableSystemclearfile('Y')
    EB.Template.setTableRelatedfiles('')
    EB.Template.setTableIspostclosingfile('')
    EB.Template.setTableEquateprefix('<PKG>.H')
    EB.Template.setTableIdprefix('')
    EB.Template.setTableBlockedfunctions('')
    EB.Template.setTableTriggerfield('')

RETURN
END
```

---

## Event Mapping Fields Definition

```jBC
$PACKAGE <PKG>.LocalDevelopments
SUBROUTINE <PKG>.DE.EVENT.MAPPING.FIELDS

    $USING EB.SystemTables
    $USING EB.API
    $USING EB.Template
    $USING DE.Config
    $USING ST.Config

    EB.SystemTables.setIdF('@ID')
    EB.SystemTables.setIdN('35')
    EB.SystemTables.setIdT('A')
    Z = 0

    Z+=1 ; EB.SystemTables.setF(Z,"XX.LL.DESCRIPTION")   ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')

    Z+=1 ; EB.SystemTables.setF(Z,"XX<DR.DE.MAPPING")    ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    EB.SystemTables.setCheckfile(Z,"DE.MAPPING":@FM:DE.Config.Mapping.MapDescription:@FM:"L.A")

    Z+=1 ; EB.SystemTables.setF(Z,"XX-XX.DR.CATEGORY")   ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    EB.SystemTables.setCheckfile(Z,"CATEGORY":@FM:ST.Config.Category.EbCatDescription:@FM:"L.A")

    Z+=1 ; EB.SystemTables.setF(Z,"XX-DR.DOC.CODE")      ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    Z+=1 ; EB.SystemTables.setF(Z,"XX-DR.USER.REF")      ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'ANY')
    Z+=1 ; EB.SystemTables.setF(Z,"XX>DR.PARAM.CODE")    ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')

    Z+=1 ; EB.SystemTables.setF(Z,"XX<CR.DE.MAPPING")    ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    EB.SystemTables.setCheckfile(Z,"DE.MAPPING":@FM:DE.Config.Mapping.MapDescription:@FM:"L.A")

    Z+=1 ; EB.SystemTables.setF(Z,"XX-XX.CR.CATEGORY")   ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    EB.SystemTables.setCheckfile(Z,"CATEGORY":@FM:ST.Config.Category.EbCatDescription:@FM:"L.A")

    Z+=1 ; EB.SystemTables.setF(Z,"XX-CR.DOC.CODE")      ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')
    Z+=1 ; EB.SystemTables.setF(Z,"XX-CR.USER.REF")      ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'ANY')
    Z+=1 ; EB.SystemTables.setF(Z,"XX>CR.PARAM.CODE")    ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')

    Z+=1 ; EB.SystemTables.setF(Z,"XX.LOCAL.REF")        ; EB.SystemTables.setN(Z,'35') ; EB.SystemTables.setT(Z,'A')

    EB.SystemTables.setV(Z + 9)

RETURN
END
```

---

## Print Interface Carrier

The carrier subroutine (`<PKG>.DE.PRINT.INTERFACE`) signature:
```jBC
SUBROUTINE <PKG>.DE.PRINT.INTERFACE(misn, deliveryPackage, genericData, errorResponse)
```

Key patterns:
```jBC
;* Error format that stops DE retry
errorResponse = 'STOP-':errorMessage

;* Response audit record
responseRecord<<PKG>.LocalDevelopments.<Pkg>DeDocuResponse.<Pkg>\1FullRequest>  = DATA.OBJ
responseRecord<<PKG>.LocalDevelopments.<Pkg>DeDocuResponse.<Pkg>\1FullResponse> = response
<PKG>.LocalDevelopments.<Pkg>DeDocuResponse.Write(deId, responseRecord)
```

---

## DateTime Formatting

T24 audit `DATE.TIME` is **multi-value** and each value is **`YYMMDDHHMM`** (10 characters),
e.g. `2612021455` = 2026-12-02 14:55. Build the display date from it:

```jBC
dateTime = EB.SystemTables.getRNew(<Contract>.<Entity>.DateTime)<1,1>   ;* or rec<...DateTime><1,1>
yy = dateTime[1,2] ; mm = dateTime[3,2] ; dd = dateTime[5,2]
hh = dateTime[7,2] ; mi = dateTime[9,2]
formattedDate = '20':yy:'-':mm:'-':dd:' ':hh:':':mi
;* Result: "YYYY-MM-DD HH:MM"
;* Weekday if the document needs it:
internalDate = ICONV('20':yy:mm:dd, 'D')
weekDay      = OCONV(internalDate, 'DWA')      ;* e.g. WEDNESDAY
```

Do **not**:
- use `OCONV(DATE(),'D4-')` / `TIME()` - that is the server clock, not the transaction time
  (wrong for history records, back-dated input and documents regenerated later);
- read `[9,2]`/`[11,2]` as hour/minute - that assumes a `YYYYMMDDHHMMSS` layout T24 does not use;
- forget `<1,1>` - a record touched twice carries two values.

---

## Language Resolution for Currency Names

```jBC
BEGIN CASE
    CASE customerLanguage EQ '1'
        currencyDisplay = currencyNameEn
    CASE customerLanguage EQ '2'
        currencyDisplay = currencyNameAr
END CASE
```

Where `currencyNameEn = currencyRecord<ST.CurrencyConfig.Currency.EbCurCcyName><1,1>` and `<1,2>` for Arabic.

---

## 9. TELLER Denominations (document FUNCTIONs)

TELLER keeps the counted notes on two different field pairs:
- `DR.DENOM` / `DR.UNIT` (`TeDrDenom` / `TeDrUnit`) — cash **received** (deposits, transfers in).
- `DENOMINATION` / `UNIT` (`TeDenomination` / `TeUnit`) — cash **paid out** (withdrawals). On a
  withdrawal every `DR.UNIT` value is `0`, so a routine reading only the DR side returns no rows and a
  total of 0.

Pick the side that actually counts notes; DR wins when both do. Skip zero-unit rows on the paid-out side.

```jBC
SELECT.DENOM.SIDE:
    denomList  = ttRecord<TT.Contract.Teller.TeDrDenom>
    unitList   = ttRecord<TT.Contract.Teller.TeDrUnit>
    skipZeroes = @FALSE
    sideUnits  = 0
    FOR i = 1 TO DCOUNT(unitList, @VM)
        sideUnits += unitList<1,i> + 0
    NEXT i
    IF sideUnits EQ 0 THEN
        denomList  = ttRecord<TT.Contract.Teller.TeDenomination>
        unitList   = ttRecord<TT.Contract.Teller.TeUnit>
        skipZeroes = @TRUE
    END
RETURN

GET.DENOM.ROWS:
    rowCount = 0
    FOR i = 1 TO DCOUNT(denomList, @VM)
        units = unitList<1,i> + 0
        IF skipZeroes AND units EQ 0 THEN CONTINUE
        rowCount += 1
        ;* read TELLER.DENOMINATION denomList<1,i> for the value, add units * value to the total,
        ;* write row rowCount of the output
    NEXT i
RETURN
```

Put this in one shared helper (e.g. `<PKG>.GET.TT.DENOM.ROWS`) so every TELLER document uses the
same rule.
