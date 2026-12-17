# Just vote no: minority shareholder voice and bank lending

> 原件 `Just vote no minority shareholder.pdf` · 共 40 页。页码按原 PDF 编排，图表和公式可按页码回查本地原件。

> 原刊部分负号在 PDF 文字层中显示异常。本文件根据原版表格恢复了这些符号，引用数值时可回查对应 PDF 页。

## PDF 第 1 页

China Finance

Just vote no: minority shareholder

Review

International

voice and bank lending

Chan Ke and Xiaodong Xu

Antai College of Economics and Management, Shanghai Jiao Tong University,

Shanghai, China

Xuezhi Zhang

Received 27 September 2025

```text
School of Business and Finance, Sun Yat-Sen University International,  Revised 20 February 2026
```

Accepted 16 April 2026

Zhuhai, China, and

Zixun Zhou

School of Business, Macau University of Science and Technology, Macao, China

### Abstract

Purpose – In China’s concentrated ownership market, vetoes against proposals sponsored by controlling shareholders and their affiliates at general meetings (GMs) constitute a salient and confrontational form of minority activism. This study exploits this setting to investigate whether banks incorporate minority shareholder voice through voting opposition into lending decisions when assessing borrower risk. Design/methodology/approach – Using hand-collected data on vetoes against insider-sponsored proposals from all annual and extraordinary GMs of A-share listed firms between 2010 and 2023, this study employs propensity score matching (PSM) and a difference-in-differences (DID) design to compare bank loan financing between vetoed firms and matched non-vetoed firms. Instrumental variable (IV) estimation, stacked DID, DID imputation, placebo tests, and alternative loan measures are further used to address endogeneity concerns and strengthen the robustness of the results. Findings – The results show that, relative to matched non-vetoed firms, vetoed firms face a significant decline in bank loan financing, regardless of proposal type. Additional analyses indicate that the decline is concentrated in short-term loans. Target firms are more likely to pledge collateral, less likely to obtain unsecured credit, and face higher loan pricing, and the contentiousness of voting outcomes is associated with greater bank loan declines. Mechanism analyses show that corporate information risk (proxied by analyst forecast dispersion and discretionary accruals), and credit risk (proxied by lower Z-scores and credit rating downgrades) increase after firms experience vetoes. Heterogeneity analyses reveal stronger adverse effects of vetoes for firms without ties to the Big 5 state-owned banks, firms attracting GM-related investor postings on official interactive platforms, firms facing independent director dissent at board deliberations, and firms receiving regulatory inquiry letters. In response, vetoed firms rely more on trade credit as a substitute financing source to counteract liquidity pressures. Practical implications – Our study enriches the literature on shareholder activism in concentrated markets where activism remains nascent and highlights the information value of minority voting dissent for banks. Corporate boards, managers, and creditors should not underestimate minority voice when assessing governance concerns and borrower risk. Originality/value – This study manually constructs a proposal-level dataset on vetoes against insider-sponsored proposals. In contrast to prior studies that examine the impact of voting on equityholders, this study focuses on the informational value of voting dissent from the perspective of an important stakeholder: banks.

Keywords Shareholder voting dissent, Bank lending, Information risk, Credit risk, Trade credit Paper type Research article

### 1. Introduction

Firms with concentrated ownership structures face inherent governance risks arising from the potential for controlling shareholders to extract private benefits at the expense of minority shareholders (Shleifer and Vishny, 1997; La Porta et al., 1999). Traditionally, minority shareholder voice has been overlooked by the dominant influence of controlling shareholders in corporate decision-making. However, as legal frameworks evolve and accountability standards strengthen, minority shareholders have increasingly emerged as pivotal players in shaping corporate policies and financial decisions (Brav et al., 2022;

China Finance Review International

JEL Classification — G34, G38, K22, M41

© Emerald Publishing Limited

```text
Funding: This paper is funded by the National Natural Science Foundation in China [grant number  e-ISSN: 2044-1401
```

p-ISSN: 2044-1398

```text
72372103].                                                                          DOI 10.1108/CFRI-09-2025-0667
```

## PDF 第 2 页

Cao et al., 2024; Chen et al., 2013; Fried et al., 2020; Li, 2021; Liu and Wu, 2023).

CFRI

Regulatory initiatives, such as minority veto rights over conflict-of-interest transactions through Majority-of-Minority (MoM) approval requirements [1], have been widely adopted around the world to amplify minority voice. This regulatory shift provides minority shareholders with meaningful avenues to affect corporate decisions through the exercise of voting rights, and creates opportunities for research on the broader economic and governance implications of minority voting dissent.

Extensive research has investigated the consequences of shareholder voting, largely focusing on firms with dispersed ownership, but has yielded mixed evidence. Proponents argue that shareholder dissent intensifies when investors perceive heightened risks of expropriation and that higher voting dissent is associated with subsequent changes in governance and non-governance outcomes, such as director and CEO turnovers (Andrei et al., 2023; Aggarwal et al., 2019; Ertimur et al., 2018), value-destroying M&Awithdrawals (Becht et al., 2016; Iliev et al., 2015), excess CEO compensation reductions (Cai et al., 2009), higher dividend payouts (Lin et al., 2023), capital expenditures, and profitability (Brunarski et al., 2015), and improvements in accounting and audit quality (Kimbro and Xu, 2016; Purohit and Desai, 2025). In contrast, opponents assert that minority shareholders often lack idiosyncratic information, causing their voting decisions to diverge from superior choices (Cassell et al., 2024) that better-informed managers could otherwise make. Minority investors are often portrayed as irrational and uninformed noise voters, casting votes randomly due to informational disadvantages and behavioral biases (Dent, 2010; Tingle, 2021), and being driven by myopia that renders them prone to destructive short-termism (Lin et al., 2023). In addition, conflicting shareholder objectives may distort voting behavior, since some investors prioritize political or social agendas over firm value maximization (Agrawal, 2012; Bolton et al., 2020; Duan et al., 2021; Zytnick and Jackson, 2024). Frequent voting pressure may also induce managerial short-termism, as managers devote resources to campaigning or adopt policies that cater to blocs of voters at the expense of long-term value. These mixed findings also highlight the role of institutional features, such as ownership structure, proposal type, and investor heterogeneity, in shaping the effects of voting on corporate behavior and financial markets.

While prior research has extensively examined how shareholder voting affects corporate strategy and performance from the perspective of shareholders, relatively little attention has been paid to its broader impact on capital market stakeholders. The rise of “stakeholder capitalism” underscores the importance of understanding how shareholder decisions affect stakeholder interests (DesJardine et al., 2023). In particular, the role of shareholder voice in shaping firms’ access to essential financial resources, such as bank credit, remains underexplored. As primary providers of external finance, banks closely monitor governance and agency problems that could impact borrower risk (Ahn and Choi, 2009; Firth et al., 2009). Shareholder votes are informative “polls” signaling investor perceptions of board effectiveness and governance quality beyond traditional performance metrics (Andrei et al., 2023; Brochet et al., 2021; Fischer et al., 2009; Hillman et al., 2011; Sauerwald et al., 2016), thereby providing banks with incremental information for debt risk evaluation. However, given the potential benefits and costs of voting, the impact of minority dissent on bank loan contracting is not clear a priori. On the one hand, opposing value-destroying proposals can deter tunneling and opportunistic behavior by controlling shareholders, thereby mitigating corporate default risk. On the other hand, outright rejection of insider proposals typically arises in the context of severe agency conflicts between controlling and minority shareholders or even control rights contests (Andrei et al., 2023; Fried et al., 2020; Hillman et al., 2011; Li, 2021; Sauerwald et al., 2016), thereby exacerbating banks’ concerns about governance instability and moral hazard in lending to vetoed firms.

Our study bridges this gap by examining how banks respond to vetoes against proposals initiated by controlling shareholders and their affiliates (i.e. persons acting in concert, directors, supervisors, and senior executives appointed by the controlling shareholders) (“controller executives” hereafter) at general meetings. These vetoes represent the most salient and confrontational form of minority shareholder activism via voting in China [2]. The

## PDF 第 3 页

Chinese context offers several advantages. First, whereas common-law jurisdictions (e.g. the China Finance U.S. and U.K.) emphasize shareholder primacy, civil law systems like China adopt a Review stakeholder-oriented approach to corporate governance (Allen et al., 2015; Denis and International McConnell, 2003). Second, unlike firms in common-law systems with wide access to diverse financing options, such as equity and bond markets, firms in civil-law countries like China rely heavily on bank loan financing (Allen et al., 2015; Chen et al., 2010; Houston and James, 1996; La Porta et al., 1997; Qian and Strahan, 2007). Third, Chinese listed corporations, similar to those in Continental Europe and other Asian countries, are characterized by concentrated ownership and business group affiliations, which give rise to acute Type II agency problems (Claessens et al., 2000; Faccio and Lang, 2002). The potential loss to minority shareholders is large enough to incentivize them to overcome passivity and actively exercise their voting rights. This can be reflected in the rising incidence of vetoes in China’s A-share capital market in recent years (see Figure 1).

Anecdotal evidence also suggests that Chinese banks closely monitor shareholder meeting voting outcomes when making loan decisions. In May 2023, Mendale Holdings (002397.SZ) held

Freq. Percent

```text
500                                                                 16%
```

450

14% 400

12% 350

10% 300

```text
250                                                                 8%
```

200

6% 150

4% 100

2% 50

```text
0                                                                 0%
```

2010 2011 2012 2013 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023

Distribution of vetoed proposals by year

(a)

```text
1200                         Freq.     Percent                   35%
```

30% 1000

25% 800

20% 600

15% 400

10% 200

5%

```text
0                                                             0%
```

Distribution of vetoed proposals by proposal type

(b)

Figure 1. Distribution of vetoed proposals. Note: Figure 1(a) plots the annual distribution of all vetoed proposals for the matched target firms in the PSM sample from 2010 to 2023. The data are manually collected from the official website CNInfo. We exclude ST, ST* firms and firms in the financial industry. After the sample screening and PSM procedure, the final matched target-firm sample contains 622 target firms with 3,128 vetoed proposals. The Figure 1(b) plots the distribution of these 3,128 vetoed proposals by proposal type

## PDF 第 4 页

its 2022 AGM, where seven out of eight proposals were vetoed. Subsequently, the Shenzhen

CFRI

Stock Exchange (SZSE) issued an inquiry letter seeking clarification on potential control disputes and requiring detailed explanations for the abstentions. In its June 27 reply [3], Mendale attributed abstentions by shareholder Jinshen New Energy to procedural defects in board approvals, inadequate operational disclosures, and concerns about potential fund misappropriation or improper benefits obtained by former management. Mendale warned that continued voting opposition might disrupt future resolutions and operations. In particular, the veto of the “Guarantee for Subsidiary’s Bank Credit” proposal could hinder the subsidiary’s access to bank bills and short-term loans, adversely affecting its business operations. Mendale also stated that it would negotiate with banks, providing additional parent-company support or pledging collateral. Similarly, Kangdaer (000048.SZ) twice failed to pass its auditor appointment proposals at its EGMs, resulting in delayed disclosure of its 2017 annual report and 2018 Q1 report, as well as subsequent CSRC administrative penalties. Pursuant to the Commercial Bank Credit Due Diligence Guidelines (CBRC 2004 No. 51) [4], Article 24 requires banks to rigorously evaluate corporate clients’ financial health in lending decisions, and Article 10 explicitly lists delayed financial disclosures and unverifiable financial records as red flags. Therefore, banks would tighten contracting terms or even refuse to extend new credit to vetoed firms.

By manually collecting proposal-level voting data from annual and extraordinary general meetings of A-share listed firms between 2010 and 2023, this study investigates how minority vetoes against controller executives’ proposals affect bank lending. Exploiting a propensity score matching (PSM) and staggered difference-in-differences (DID) specification with firm and year fixed effects, we find that, compared to matched non-vetoed firms, target firms experience a significant reduction in bank loan financing, regardless of proposal type. On average, target firms’ total bank loan ratio declines by about 8.94% of the sample mean after vetoes. Importantly, the intensity of dissenting votes contains additional information content for banks, with higher contentiousness of voting outcomes associated with greater bank loan declines. Our findings remain robust after addressing endogeneity concerns and conducting a series of robustness checks, including instrumental variable estimation, stacked DID, DID imputation, alternative bank loan measures, narrower event window around vetoes, and placebo tests.

Our additional analyses reveal that target firms suffer a sharper decline in short-term loans. This aligns with prior evidence that banks’ short-term lending decisions are primarily driven by commercial judgments, are more susceptible to negative borrower signals, and can be adjusted relatively flexibly, whereas long-term bank credit in China remains largely relationship-based (Firth et al., 2009; Chen et al., 2013) [5]. Moreover, target firms are more likely to pledge collateral, less likely to obtain unsecured credit, and face higher bank loan pricing. Mechanism analyses show that vetoes exacerbate corporate information risks (proxied by higher analyst forecast dispersion and greater discretionary accruals) and credit risks (proxied by lower Altman’s Z scores and credit rating downgrades), thereby constraining corporate access to bank credit. Heterogeneity analyses indicate that the adverse effects of vetoes are more pronounced for firms without lending relationships with state-owned Big 5 banks, for those receiving investor GM-related comments on official interactive platforms, for those experiencing independent director dissent at board meetings, and for those undergoing regulatory investigations. In response to tightened bank credit, target firms resort to trade credit as an alternative liquidity source.

Our contributions are threefold. First, we shed new light on the informativeness and effectiveness of minority shareholder voice, enriching the broader literature on shareholder voting (e.g., Armstrong et al., 2013; Cu~nat et al., 2012; Chen et al., 2013; Becht et al., 2016; Aggarwal et al., 2019; Li, 2021; Andrei et al., 2023; Brav et al., 2022; Dressler and Mugerman, 2022; Ke et al., 2024). Unlike prior studies that focus on voting on specific items and their wealth effects, we examine the impact of vetoes against all controller-initiated proposals on bank credit. Second, we contribute to the shareholder activism literature from a signaling perspective by showing that voting serves as a cost-effective form of activism with real consequences for corporate decision-making. This is particularly relevant for minority shareholders with minimal ownership stakes, who face prohibitively high costs when pursuing

## PDF 第 5 页

alternative activism channels (Brochet et al., 2021). Finally, we complement the literature on China Finance the determinants of bank loan contracting. While prior studies highlight the role of shareholder Review litigation (Deng et al., 2014), internal control weaknesses (Kim et al., 2011; Costello and International Wittenberg-Moerman, 2011), financial misreporting (Graham et al., 2008), audit opinions (Chen et al., 2016), and political connections (Firth et al., 2009), the informativeness of shareholder voting in shaping bank credit allocation remains largely unexplored. Our evidence shows that banks incorporate agency risks signaled by vetoes into their lending decisions.

The remainder of this paper proceeds as follows. Section 2 introduces the institutional background. Section 3 presents data, methodology and summary statistics. Section 4 reports empirical results and robustness checks. Section 5 presents the results of mechanism and heterogeneity analysis. Section 6 presents further analysis of firm responses. Section 7 concludes.

### 2. Institutional background

### 2.1 The classification of general meeting (GM) proposals

Corporate decision-making in China is distinctly shareholder-centric. Under the Company Law, the general meeting (GM) is vested with broad authority [6]. Proposals submitted to and voted at GMs fall into two categories, routine and special proposals (see Appendix 2 for details). Special resolutions typically involve major corporate decisions and require approval by at least two-thirds of the votes cast at the meeting (a super-majority threshold). Routine proposals, by contrast, address ordinary business matters and need to pass with approval from more than one-half of the votes cast (a simple majority). A recent study proves that shareholders can differentiate between proposals that are more prone to conflicts of interest and those involving limited conflict when casting their votes (Dressler and Mugerman, 2022). Therefore, we categorize vetoed proposals into 11 categories, as shown in Panel C, Table 1, following the classification framework prescribed by the PRC Company Law and the CSRC-enacted Guidelines for Articles of Association of Listed Companies.

### 2.2 Important voting mechanisms and minority voice

Votes are cast by shareholders in Chinese listed firms at both AGMs and EGMs. As mandated, listed companies must hold an AGM annually, while EGMs must be convened within 2 months of any of the circumstances prescribed by the PRC Company Law and corporate charter occurring. Generally, each share is entitled to one vote on each voting item. The one share – one vote rule is, however, subject to notable exceptions, such as the cumulative voting (CV) and majority-of-minority voting. In addition, separate vote count mechanism and online voting are introduced to amplify minority voice.

Cumulative Voting (CV) is designed to encourage minority shareholder representation on the board and strengthen their voice. Under CV, each shareholder is allocated votes equal to the number of shares held multiplied by the number of directors to be elected. Shareholders may concentrate all their votes on a single candidate, allowing that candidate to be elected with support from less than a majority of shares. This mechanism requires collaboration among various substantial shareholders and, in many cases, dispersed minority investors, and therefore a greater voice.

Majority-of-Minority (MoM) voting provides additional protection for minority shareholders in conflict-of-interest transactions by mandating approval from “disinterested” shareholders (typically the case for sponsors), while excluding votes from related or affiliated parties. In the Chinese context, when deliberating on related-party transactions (RPTs) where the controlling shareholders engage in transactions with their affiliates, the exclusion of “interested” shareholder votes empowers minority shareholders to vote down block value-expropriating proposals that may transfer corporate resources to the controllers, thereby protecting minority shareholder interests in RPTs (Cao et al., 2024).

Separate Vote Count (SVC) for minority shareholders. Since 2006, Chinese listed firms have been required to disclose shareholder turnout and voting outcomes after each GM. Such

## PDF 第 6 页

Table 1. Sample development and distribution

CFRI

Panel A. Sample selection

Step 1: Manually collected data of vetoes of proposals of AGMs and EGMs of A-share listed firms from 2010 to 2023

from CNInfo (http://www.cninfo.com.cn)

```text
Initial number of vetoed proposals                                                 3,804
Initial number of listed firms with at least one vetoed proposal                   778
```

Step 2: Merge firm-level veto data with bank loan variables and other control variables

```text
Initial firm-year observations                                                     52,513
```

Step 3: Sample screening Less: ST, ST* firms

Less: firms in the financial industry Less: observations with missing bank loan information or key control variables Less: firms whose vetoed proposals are not submitted by the controlling shareholders or their affiliated parties (“controller executives”) Less: observations outside the three-year window before and after the first veto

```text
Remaining firm-year observations                                                   36,518
```

Step 4: Propensity score matching (PSM)

```text
Final number of vetoed proposals                                                   3,128
Matched target firms                                                               622
Final firm-year observations within a symmetric seven-year [−3, +3] event window   5,854
```

Panel B. Distribution of vetoes by 2012 CSRC industry codes

```text
IndCode     Industry                                                         Freq.     Firm
A           Agriculture, Forestry, Animal Husbandry, and Fishery             134       14
B           Mining                                                           39        17
C           Manufacturing                                                    1,871     393
D           Production and Supply of Electricity, Heat, Gas, and Water       134       21
E           Construction                                                     123       19
F           Wholesale and Retail Trade                                       267       39
G           Transportation, Storage, and Postal Services                     76        17
H           Accommodation and Catering                                       13        6
I           Information Transmission, Software, and Information Technology Services  82  25
K           Real Estate                                                      120       28
L           Leasing and Business Services                                    23        10
M           Scientific Research and Technical Services                       29        7
N           Water Conservancy, Environment, and Public Facilities Management  28       7
O           Resident Services, Repair, and Other Services                    5         1
P           Education                                                        3         2
Q           Health and Social Work                                           9         6
R           Culture, Sports, and Entertainment                               10        5
S           Comprehensive                                                    162       5
Total                                                                        3,128     622
```

Panel C: Distribution of vetoes by proposal type

```text
Proposal types          Topics                                                Freq.  Percent
Director elections      Appointment, removal, or changes of board of directors/  339  10.84%
```

independent directors/supervisors

```text
Equity financing        Private placements, convertible bonds, etc.           972    31.07%
Debt financing          Bonds/bills issuance, bank borrowing, sale and leaseback  121  3.87%
Related-party transactions  Approval/authorization of routine related-party transactions  282  9.02%
```

(RPTs) (RPTs) and transaction caps

```text
Intercorporate loans    Loan guarantees or financial support to subsidiaries, related  82  2.62%
```

parties, or third parties

```text
Mergers and acquisitions  Mergers and acquisitions, equity acquisitions, restructuring, etc.  607  19.41%
```

(M&As)

## PDF 第 7 页

Table 1. Continued China Finance

Review <sup>Panel</sup> C: Distribution<sup>of</sup> vetoes<sup>by</sup> proposal<sup>type</sup> International

```text
Proposal types          Topics                                                Freq.  Percent
Compensation plans      Remuneration schemes, equity incentive plans, employee stock  147  4.7%
```

ownership plans, etc.

```text
Auditor ratification    Appointment/renewal of auditors and audit fees        45     1.44%
Charter amendments      Changes in business scope, registered capital, etc.   120    3.84%
Miscellaneous           Share repurchases, changes to controlling shareholders’  84  2.69%
```

commitments, etc.

```text
Daily business operation  Board/supervisory reports, profit distribution, budgets, loss  329  10.52%
```

recovery, annual reports, etc.

```text
Total                                                                         3,128  100%
```

Panel D: Shareholder voting outcomes by proposal type

```text
                Overall voting outcomes (Obs 5 3,128)  Minority voting outcomes (Obs 5 2,040)
                (1)      (2)         (3)          (4)         (5)            (6)
                VoteFor  VoteAgainst  VoteAbstain  MinVoteFor  MinVoteAgainst  MinVoteAbstain
ProposalType    (%)      (%)         (%)          (%)         (%)            (%)
Director elections 21.25  67.83      10.92        39.22       48.86          11.92
Equity financing  42.45  50.74       6.81         53.30       40.37          6.33
Debt financing  31.64    48.42       19.94        43.53       42.31          14.16
Related-party   24.27    63.33       12.40        33.06       56.02          10.92
```

transactions

(RPTs)

```text
Intercorporate  32.00    57.42       10.58        47.22       43.95          8.83
```

loans

```text
Mergers and     40.85    51.99       7.16         58.40       33.80          7.80
```

acquisitions

(M&As)

```text
Compensation    32.98    62.68       4.34         36.76       52.19          11.05
```

plans

```text
Auditor         19.27    52.73       28.00        51.82       40.16          8.02
```

ratification

```text
Charter         31.76    61.39       6.85         49.49       42.42          8.09
```

amendments

```text
Miscellaneous   40.42    49.49       10.09        56.38       39.80          3.82
Daily business  23.62    64.20       12.18        25.00       61.15          13.85
```

operation

```text
Total           34.29    56.44       9.27         46.55       44.39          9.06
```

Note(s): Panel A summarizes the sample construction process. We manually collect data on proposal vetoes from both annual general meetings (AGMs) and extraordinary general meetings (EGMs) of A-share listed firms on the SHSE and SZSE over the period 2010–2023. Firms that experience at least one insider proposal veto during the sample period are defined as target firms (treatment group), whereas firms without any proposal veto are defined as non-target firms (control group). Panel B reports the industrial distribution of vetoed proposals. Panel C shows the distribution of vetoed proposals proposal type. Avetoed proposal is classified as a related-party transaction (RPT) proposal if the corresponding general meeting resolution announcement explicitly identifies it as involving related parties. Notably, some categories of special resolutions may also involve related parties (e.g. loan guarantees provided to subsidiaries or affiliated entities, or M&A transactions conducted between related parties). In such cases, we still classify the vetoed proposals according to their primary proposal type, rather than reassigning them to the RPTcategory. In addition, certain proposals, including the election of directors and supervisors, major asset restructurings, and private placements, are subject to item-by-item voting requirements. Panel D summarizes the percentage of votes cast for, against, and abstaining votes for all vetoed proposals. Columns (1) to (3) report overall voting outcomes, while columns (4) to (6) report the voting outcomes of regulatory minority investors (ownership < 5%). Under the CSRC’s 2014 Rules for Shareholders’ Meetings of Listed Companies, votes of minority investors must be counted separately and disclosed in a timely manner when a general meeting considers major matters that may materially affect their interests. Therefore, minority voting outcomes are available only after 2014, and the number of observations for minority voting outcomes is smaller than overall voting outcomes

## PDF 第 8 页

disclosures include the number of shareholders (and their proxies) in attendance, the number and

CFRI

percentage of shares they hold, meeting address, voting method, proposal content, sponsor identity, and outcomes for all resolutions. On December 2013, the General Office of the State Council issued the Opinions on Further Strengthening the Protection of Legitimate Rights and Interests of Small and Medium Investors in Capital Markets, which called for establishing a separate vote count and disclosure mechanism for minority shareholders when listed firms submit proposals that materially affect minority interests. This mandate was later operationalized through the CSRC’s 2014 revision of the Rules for Shareholders’ Meetings of Listed Companies [7]. Accordingly, systematic disclosure of voting outcomes of minority shareholders whose ownership is less than 5 percent is only available from 2014 onward. Online voting was introduced in 2004 and subsequently made mandatory for public companies listed on the Shenzhen and Shanghai Stock Exchanges (SZSE and SHSE) in 2014 and 2015, respectively, thereby ensuring broader voting accessibility and participation for minority shareholders in corporate governance.

### 3. Hypothesis development

### 3.1 Minority shareholder vetoes and bank loan financing

Shareholder voting is fundamental to corporate governance (Yermack, 2010). Although voting results are publicly disclosed, the underlying rationale, negotiation and deliberation processes, and informational basis behind vetoes are largely unobservable, making it difficult for banks to ascertain whether a veto reflects effective oversight or merely private agenda pursuits, and what implications it has for future cash flows. In theory, the effect of vetoes on bank lending can go either way and depends on how banks interpret vetoes and their impact on borrower default risk and repayment capability. Drawing on agency theory, signaling theory, and the literature on shareholder activism and voting, we develop two competing hypotheses: the “Governance Effect Hypothesis” posits that vetoes reflect active shareholder monitoring that may benefit banks and improve credit quantity. By contrast, the “Signaling Effect Hypothesis” posits that vetoes serve as warning signals that alert banks to severe underlying agency conflicts within the firms.

The Governance Effect Hypothesis maintains that vetoes reflect minority shareholders’ collective monitoring efforts against value-expropriating proposals by controller executives, thereby disciplining their tunneling and opportunistic behavior. If so, banks tend to regard vetoes as governance corrections and are therefore more willing to extend credit to vetoed firms under more favorable contracting terms. Several studies provide support for this argument. For example, Chen et al. (2013) find that segmented voting regulation provides minority shareholders with increased control over corporate decisions and deters managers from proposing value-decreasing equity offerings. Fried et al. (2020) document that minority veto rights over RPTs constrain pay tunneling by controller executives and induce executive turnover. In addition, MoM disapproval of controller-sponsored RPTs improves investment efficiency (Cao et al., 2024), deters controller expropriation and enhances firm value (Huang et al., 2025; Li, 2021). If banks anticipate governance improvements after vetoes, perceive lower default risk, and place more weight on this factor in borrower credit evaluations, they may expand credit supply to vetoed firms.

Accordingly, we propose the following hypothesis:

H1a. Vetoes improve corporate access to bank loan financing, ceteris paribus.

Alternatively, the Signaling Effect Hypothesis posits that vetoes create a “whistle-blowing” effect, alerting banks to severe shareholder conflicts and underlying governance deficiencies in target firms, thereby exacerbating banks’ perceptions of default risk and limiting their credit allocation. Under this hypothesis, banks predominantly interpret vetoes as risk-warning signals for three reasons. First, banks incorporate corporate governance factors into credit risk assessments and loan decisions and are highly sensitive to negative events and internal governance conflicts, because such conflicts directly threaten expected cash flows and debt repayment (Chen et al., 2016, 2023, 2026; Duong et al., 2024; Kim et al., 2011). In the presence

## PDF 第 9 页

of a controlling shareholder, minority shareholders are typically at an informational and China Finance bargaining disadvantage, and their voting dissent rarely succeeds in blocking controller Review proposals. Therefore, in practice, vetoes typically arise in the context of severe agency conflicts International between the controlling and minority shareholders or even control battles. Public veto announcements often trigger adverse market reactions, extensive media coverage, regulatory inquiries, or even litigation, all of which raise banks’ concerns about governance failures or decision-making frictions in target firms. Even when a veto is intended as a form of monitoring, substantial voting dissent itself signals shareholder discontent and the potential for private-benefit extraction (Cao et al., 2024; Fried et al., 2020; Li, 2021), which can damage managerial and board credibility and reputation and intensify banks’ concerns about borrower moral hazard.

Second, banks’ risk aversion and short-term loan preferences determine that banks generally place greater emphasis on evaluating borrowers’ risk profiles, short-term liquidity and repayment capacity to ensure the safety of credit funds, while attaching less weight to uncertain governance changes that vetoes may bring. Extensive evidence from China documents that banks systematically prioritize short-term credit over long-term lending due to risk aversion and safety concerns (e.g. Fan et al., 2012; Liu et al., 2023; Li et al., 2024). For banks, a veto’s potential governance improvements remain unclear ex ante, even if such improvements occur, they are gradual and require a relatively long period to materialize. In other words, the benefits of vetoes – such as lower default risk or higher credit returns – are unlikely to materialize immediately. However, the adverse effects of vetoes are immediate, since they can obstruct key corporate decisions, such as disposal of non-performing assets, long-term R&D projects, or strategic adjustments, thereby undermining firms’ operational stability, threatening profitability prospects, and increasing default risk.

Third, from a contractual perspective, banks must first identify reliable and legitimate repayment sources when extending loan facilities to listed firms and their affiliates, among which guarantees an important source of repayment and require approval by the shareholders’ meeting. Under applicable laws, material guarantees provided by listed firms, including guarantees for their own borrowings, require approval by the shareholders’ meeting. Article 16 of the Company Law of the People’s Republic of China (2005 revision) stipulates that a firm’s investments or guarantees for others must be approved by the board and shareholders’ meeting, and that any guarantee provided for shareholders or the actual controllers must obtain shareholders’ meeting approval [8]. By reviewing voting results, banks can infer investor attitudes toward financing arrangements, guarantees, capital allocation, and controller expropriation risks, thereby aligning their lending decisions with their own interests. A veto invalidates a listed firm’s loan guarantees, exposing banks to litigation risks arising from procedural defects if the borrower company defaults [9]. Consequently, banks may refrain from extending new credit to vetoed firms or tighten loan contracting terms. Accordingly, we propose the following hypothesis:

H1b. Vetoes constrain corporate access to bank loan financing, ceteris paribus.

### 4. Data and methodology

### 4.1 Data source and sample selection

The challenge of accessing voting records leaves the information content of minority shareholder voting in bank lending largely unexplored. We therefore manually collected voting data from CNInfo [10], an official website designated by the CSRC for online company document disclosure. For empirical analysis, firms that have experienced at least one veto of controller proposals by minority shareholders during the sample period are treated as target firms, while those that have never experienced a veto are treated as non-target firms. Bank loan data are obtained from RESSET and CSMAR and are cross-verified across the two databases. Financial data are obtained from CSMAR. Investor postings on two interactive investor platforms (Hu Dong Yi and e Hu Dong) are from CNRDS.

## PDF 第 10 页

We investigate the dynamics of bank loans from three years before to three years after the

CFRI

target firms’ first vetoes. As shown in Panel A of Table 1, we first bulk-downloaded all general meeting announcements of A-share firms listed on the SHSE and SZSE from 2010 to 2023. Although regulations require firms to publicize meeting resolution announcements, these documents lack a standardized disclosure format. We therefore manually extracted information from these documents, including meeting date, address, shareholder turnout, proposal content, sponsor identity [11], voting method, and the percentages of votes cast as “for,” “against,” and “abstain” for each proposal. Initially, we identified 3,804 vetoed proposals from 778 listed firms. After merging the firm-year-level veto data with bank loan data and firm-specific control variables, we conducted a series of data cleaning procedures. Specifically, we excluded listed firms that are: (1) labeled as ST or *ST, (2) in the financial industry; (3) with missing bank loan data or key control variables, (4) whose vetoed proposals were not submitted by controller executives; and (5) outside the event window, defined as the three years before and after the firms’ first vetoes. These filters yield a final panel dataset of 36,518 firm-year observations. Finally, to select treatment and control firms, for each firm with vetoes (treatment group), we identify a matching firm that has never been vetoed but shares similar firm characteristics using a PSM approach. This process resulted in 5,854 firm-year observations within a symmetric seven-year event window [−3, 3] around the firms’ first vetoes. The final matched sample includes 622 treated firms and 3,128 vetoed proposals. Variable definitions are shown in Table A1.

### 4.2 Summary statistics

Table 1, Panel B reports the industrial distribution of vetoed proposals and treatment firms, according to the 2012 CSRC industry classification. Manufacturing dominates the sample, with 1,871 vetoed proposals involving 393 treated firms. Other sectors also exhibit meaningful levels of minority vetoes, including wholesale and retail trade, which records 267 vetoes across

### 39 treated firms. Panel C categorizes vetoed proposals by type and reports their frequencies and

percentages. Special vetoes are concentrated in governance related items. The four most frequent categories, equity financing (31.07%), mergers and acquisitions (19.41%), director elections (10.84%), and related-party transactions (9.02%), together account for 70.34% of all vetoed proposals. This pattern indicates that proposals more prone to conflicts of interest face greater shareholder opposition. By contrast, routine agenda items such as auditor ratification (1.44%) rarely suffer a veto. Panel D reports average voting outcomes for vetoed proposals by type. Overall, vetoed proposals receive 34.29% votes for, 56.44% votes against, and 9.27% abstentions. Minority voting outcomes are available only after the 2014 separate vote count rule. Among regulatory minority investors (ownership < 5%), vetoed proposals on average receive 46.55% votes for, 44.39% votes against, and 9.06% abstentions. Table 2 reports descriptive statistics for the post-match sample over the seven-year event window [−3, +3] around vetoes, comprising 5,854 firm-year observations. The average BankLoanRatio is 0.179 (s.d. 5 0.149), indicating substantial cross-firm variation in bank financing dependence. The average lnBankLoan is 17.990 (s.d. 5 6.946). In terms of loan structure, 61.1% of firms obtained credit loans annually, while 49.3% pledged collateral for loans. Within the matched sample, 12.3% of firms undergo at least one veto annually.

### 5. Empirical results

### 5.1 Propensity score matching (PSM)

We employ a PSM-DID design to examine the effects of minority vetoes on bank loan financing. For each veto firm (treatment group), we identify a comparable firm that has never been vetoed during the sample period (control group). In the first stage, we estimate the probability of a veto using a Probit model at the firm-year level. Specifically, we regress the incidence of a veto on lagged firm characteristics and include industry and year fixed effects. The obtained coefficients are used to estimate a propensity score for each firm-year observation. The probit model is specified as Eq. (1):

## PDF 第 11 页

Table 2. Descriptive statistics (matched sample) China Finance

Review

```text
Variable     N     Mean    SD     Min     p25    p50     p75    Max       International
```

Dependent variables

```text
BankLoanRatio   5,854   0.179    0.149    0.000     0.047     0.156    0.282    0.561
LoanRatio       5,854   0.333    0.233    0.000     0.130     0.333    0.509    0.831
lnBankLoan      5,854   17.990   6.946    0.000     18.620    20.220   21.540   24.820
ShortLoanRatio  5,854   0.107    0.106    0.000     0.016     0.080    0.167    0.416
lnShortLoan     5,854   16.710   7.560    0.000     17.740    19.700   20.850   23.630
LongLoanRatio   5,854   0.053    0.080    0.000     0.000     0.015    0.075    0.356
lnLongLoan      5,854   12.260   9.647    0.000     0.000     17.880   20.140   24.280
Collateral      5,854   0.493    0.500    0         0         0        1        1
Credit          5,854   0.611    0.487    0         0         1        1        1
```

Independent variables

```text
Veto            5,854   0.617    0.486    0         0         1        1        1
Special         5,854   0.526    0.499    0         0         1        1        1
Routine         5,854   0.165    0.371    0         0         0        0        1
VetoDum         5,854   0.123    0.329    0         0         0        0        1
VetoPost        5,854   0.380    0.485    0         0         0        1        1
SpecialPost     5,854   0.314    0.464    0         0         0        1        1
RoutinePost     5,854   0.099    0.299    0         0         0        0        1
```

Additional analysis variables

```text
AbsDisAcc       3,951   0.079    0.088    0.001     0.022     0.049    0.100    0.436
Dispersion      4,647   0.043    0.064    0.000     0.006     0.019    0.049    0.314
Zscore          5,784   4.223    5.469    −0.163    1.454     2.583    4.564    35.970
CreditRating    1,214   18.460   1.427    15        18        18       19       21
StateBank5      5,854   0.328    0.470    0         0         0        1        1
GM Questions    5,854   0.373    0.484    0         0         0        1        1
IndirDissent    5,854   0.023    0.150    0         0         0        0        1
Sanction        5,854   0.116    0.320    0         0         0        0        1
TotalTC         5,854   0.181    0.121    0.009     0.087     0.152    0.254    0.537
SupplierTC      5,854   0.148    0.103    0.006     0.069     0.122    0.205    0.467
CustomerTC      5,854   0.036    0.057    0.000     0.004     0.014    0.039    0.307
```

Control variables

```text
Size            5,854   22.350   1.310    19.880    21.450    22.190   23.100   26.320
SOE             5,854   0.454    0.498    0         0         0        1        1
Top1            5,854   31.490   14.350   8.380     20.600    29.230   41.060   74.240
Growth          5,854   0.143    0.428    −0.580    −0.061    0.073    0.240    2.287
Leverage        5,854   0.488    0.209    0.050     0.328     0.493    0.646    0.914
ROA             5,854   0.016    0.071    −0.269    0.005     0.023    0.047    0.194
CashRatio       5,854   0.135    0.108    0.009     0.059     0.105    0.177    0.667
PPE             5,854   0.226    0.172    0.002     0.090     0.189    0.330    0.684
Return          5,854   0.118    0.483    −0.573    −0.214    0.016    0.319    2.088
Dividend        5,854   0.586    0.493    0         0         1        1        1
```

VetoDum<sub>it</sub> = α<sub>0</sub> + α<sub>1</sub>Size<sub>it</sub>−<sub>1</sub> + α<sub>2</sub>SOE<sub>it</sub>−<sub>1</sub> + α<sub>3</sub>Top1<sub>it</sub>−<sub>1</sub> + α<sub>4</sub>Growth<sub>it</sub>−<sub>1</sub> + α<sub>5</sub>Leverage<sub>it</sub>−<sub>1</sub>

+ α<sub>6</sub>ROA<sub>it</sub>−<sub>1</sub> + α<sub>7</sub>CashRatio<sub>it</sub>−<sub>1</sub> + α<sub>8</sub>PPE<sub>it</sub>−<sub>1</sub> + α<sub>9</sub>Return<sub>it</sub>−<sub>1</sub>

+ α<sub>10</sub>Dividend<sub>it</sub>−<sub>1</sub> + Industry FE + Year FE + ε<sub>it</sub>

(1)

where VetoDum<sub>it</sub> is an indicator equal to one if firm i experiences at least one minority veto in year t, and 0 otherwise. Following prior studies on shareholder activism and voting (e.g.

## PDF 第 12 页

Aggarwal et al., 2019; Andrei et al., 2023; Sauerwald et al., 2016), we include a standard set of

CFRI

firm characteristics capturing ownership concentration, performance, payout policy, and financial conditions to predict the incidence of a veto. Specifically, firm size (Size) captures differences in firm visibility, organizational complexity, and shareholder base, all of which may affect the likelihood of shareholder voting dissent. Larger firms typically exhibit more dispersed ownership, which exacerbates free riding and makes it more difficult for minority shareholders to coordinate collective action. Greater ownership by the largest shareholder (Top1) may weaken minority voice. Higher levels of debt (Leverage) on the one hand increase corporate financial risk but on the other hand also strengthen creditor fiscal discipline, which constrains managers’ ability to engage in self-serving transactions, such as “empire-building” (Hart, 1996), thereby affecting the likelihood of a veto. The free cash flow hypothesis suggests that managers are more likely to invest excess cash in negative NPV projects rather than distribute it to shareholders (Jensen, 1986), implying that companies with higher cash holdings (CashRatio) may face stronger dissent. Conversely, dividend payouts may mitigate agency concerns and reduce minority opposition. Consistent with agency theory, more profitable firms (ROA) and firms with better stock performance (Return) would be less likely to experience voting dissent and vetoes. We further control for firms’ growth opportunities (Growth), asset tangibility (PPE), annual stock returns (Return), and cash dividends (Dividend). Variable definitions are provided in Appendix 1. All covariates are lagged by one year to mitigate endogeneity concerns. We also include industry and year fixed effects. All continuous variables are winsorized at the 1st and 99th percentiles.

Table 3, Panel A reports the first-stage probit estimates from Eq. (1). The results indicate that the likelihood of experiencing a veto against insider-sponsored proposals decreases with firm size, largest shareholder ownership, profitability, stock performance, and dividend payout, and increases with SOE status and leverage. These findings are consistent with Goranova and Ryan’s (2014) findings about firm-level antecedents of shareholder activism. We then implement PSM using one-to-one nearest -neighbor matching without replacement, with a caliper of 0.01 [12]. For each treated firm, we identify a control firm that has never been vetoed during the sample period but exhibits the closest propensity score. We conduct subsequent analyses using a symmetric event window of [−3, +3] around the first veto event. The resulting matched sample contains 5,854 firm-year observations. Of these, 3,612 are treated observations and 2,242 are control observations. Panel B presents the PSM balancing test results. After matching, treated and control observations exhibit no statistically significant differences in covariate means. Subsequent empirical analyses are based on the matched sample to alleviate concerns about observable differences between treatment and control firms.

### 5.2 Baseline regression

Using the matched sample of treatment and control firms over a seven-year window surrounding the first vetoes [−3,+3], we estimate the following difference-in-differences (DID) model as Eq. (2):

```text
BankLoanit = ait + β Vetoi3Postit + y0Zit + Firmi + Yeart + εit  (2)
```

where BankLoan<sub>it</sub> is alternatively proxied by: (1) BankLoanRatio<sub>it</sub>, calculated as total bank loans scaled by total assets. lnBankLoan<sub>it</sub>, calculated as the natural logarithm of one plus total bank loans. Veto<sub>i</sub> is an indicator equal to 1 if firm i experiences at least one veto during the sample period, and 0 otherwise. Post<sub>it</sub> equals 1 for the years on and after the first veto year of firm i, and 0 otherwise. Z<sub>it</sub> includes controls used in the first-stage probit model in the PSM to account for firm characteristics that may affect the probability of a veto. We include firm and year fixed effects to absorb time-invariant firm heterogeneity and common shocks. Standard errors are clustered at the firm level.

## PDF 第 13 页

Table 3. Propensity score matching (PSM) China Finance

Review

Panel A: First-stage probit model

International

```text
Dependent                                                                                (1)
```

variable VetoDumt

```text
Sizet−1                                                                                  −0.028*
```

(−1.731)

```text
SOEt−1                                                                                   0.071*
```

(1.954)

```text
Top1t−1                                                                                  −0.006***
```

(−5.136)

```text
Growtht−1                                                                                −0.006
```

(−0.146)

```text
Leveraget−1                                                                              0.268***
```

(2.602)

```text
ROAt−1                                                                                   −1.109***
```

(−3.332)

```text
CashRatiot−1                                                                             −0.115
```

(−0.702)

```text
PPEt−1                                                                                   0.092
```

(0.713)

```text
Returnt−1                                                                                −0.070*
```

(−1.771)

```text
Dividendt−1                                                                              −0.188***
```

(−4.907)

```text
_cons                                                                                    −1.110**
```

(−2.498)

```text
Industry FE                                                                              Yes
Year FE                                                                                  Yes
N                                                                                        35,943
Pseudo R2                                                                                0.0614
```

Panel B: PSM balancing test

%

```text
               Unmatched/      Mean                                 reduct     t-test
Variable       matched         Treated      Control     %bias       bias       t             p > t
Size           U               22.182       22.237      −4.2                   −1.180        0.237
               M               22.191       22.185      0.5         89.3       0.090         0.928
SOE            U               0.437        0.356       16.5                   4.650         0.000
               M               0.437        0.436       0.2         98.7       0.040         0.967
Top1           U               31.532       33.985      −16.7                  −4.600        0.000
               M               31.539       31.351      1.3         92.3       0.260         0.797
Growth         U               0.136        0.166       −7.2                   −2.150        0.031
               M               0.135        0.134       0.4         94.2       0.080         0.936
Leverage       U               0.484        0.427       27.5                   7.750         0.000
               M               0.483        0.485       −0.6        97.7       −0.120        0.903
ROA            U               0.016        0.037       −33.4                  −10.080       0.000
               M               0.016        0.015       1.3         96.1       0.240         0.807
CashRatio      U               0.138        0.160       −18.1                  −4.890        0.000
               M               0.137        0.136       1.3         93         0.270         0.789
PPE            U               0.232        0.211       12.7                   3.760         0.000
               M               0.233        0.234       −0.7        94.3       −0.140        0.891
Return         U               0.141        0.132       1.6                    0.450         0.651
               M               0.140        0.146       −1.1        35.3       −0.210        0.835
Dividend       U               0.544        0.722       −37.4                  −10.960       0.000
               M               0.547        0.546       0.1         99.7       0.020         0.981
```

Note(s): Panel A presents the results of the first stage probit regression. The dependent variable is VetoDum, an indicator equal to 1 if firm i experiences a veto in year t, and 0 otherwise. Panel B shows differences in variables for firms after matched by PSM (Number of observations of post-match sample: 5,854). All variables are defined in Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Robust z-statistics based on heteroskedasticity-adjusted standard errors are reported in parentheses. For brevity, the coefficients for the industry and year dummies are omitted. t-statistics in parentheses.<sup>*</sup>p < 0.1,

** ***

p < 0.05, p < 0.01

## PDF 第 14 页

The baseline results are reported in Table 4. Columns 1 and 2 present estimates using the

CFRI

full sample. Columns (3) and (4) report results using the post-match sample. Across specifications, the coefficient on Veto×Postis negative and statistically significant, indicating that firms experiencing minority vetoes subsequently obtain less bank loan financing. The magnitude of the effect of vetoes is also economically meaningful. For example, in Column (3), the estimated coefficient is−0.016, indicating that relative to control firms, treatment firms experience bank loan declines by about 8.94% (50.016/0.179*100%) relative to the sample mean. Overall, the evidence suggests that minority shareholder vetoes are followed by a significant decline in firms’ access to bank loan financing.

### 5.3 Parallel trends assumption test

We next investigate whether the observed bank loan declines following vetoes reflects a trend of pre-veto differential trends between treatment and control firms. To validate the parallel trends assumption, we estimate an event-time DID specification that allows the treatment

Table 4. Baseline regression: vetoes and bank lending

Pre−match Post−match

```text
                  (1)                 (2)              (3)                  (4)
                  BankLoanRatio       lnBankLoan       BankLoanRatio        lnBankLoan
                        ***                 **               ***                  **
Veto×Post         −0.007              −0.330           −0.016               −0.557
                  (−2.890)            (−2.152)         (−3.465)             (−2.228)
                      ***                 ***               ***                 ***
Size              0.017               2.188            0.021                2.100
                  (12.092)            (26.517)         (4.912)              (11.474)
SOE               −0.004              −0.417**         0.010                0.008
                  (−1.202)            (−2.136)         (0.941)              (0.016)
Top1              0.000***            0.004            0.001***             0.017
                  (4.499)             (0.801)          (3.135)              (1.366)
Growth            −0.006***           0.245***         −0.005*              −0.048
                  (−4.619)            (3.202)          (−1.657)             (−0.322)
                      ***                  ***              ***                 ***
Leverage          0.415               11.062           0.420                9.535
                  (72.463)            (31.202)         (25.123)             (10.970)
ROA               −0.072***           −0.164           −0.052**             2.718**
                  (−7.271)            (−0.235)         (−2.057)             (2.063)
                        ***                 ***              *                    ***
CashRatio         −0.034              −8.746           −0.029               −8.813
                  (−7.456)            (−19.680)        (−1.747)             (−7.041)
                      ***                 ***               ***                 *
PPE               0.094               3.023            0.056                2.056
                  (12.348)            (6.617)          (2.704)              (1.887)
Return            −0.001              −0.068           0.000                −0.131
                  (−1.491)            (−0.930)         (0.142)              (−0.795)
Dividend          −0.002              −0.100           −0.003               −0.019
                  (−1.300)            (−1.199)         (−0.851)             (−0.099)
                        ***                  ***             ***                   ***
_cons             −0.441              −35.994          −0.517               −33.220
                  (−13.909)           (−19.689)        (−5.542)             (−8.165)
Firm FE           Yes                 Yes              Yes                  Yes
Year FE           Yes                 Yes              Yes                  Yes
N                 36,518              36,518           5,854                5,854
Adjusted-R2       0.799               0.630            0.789                0.642
```

Note(s): This table shows the impact of vetoes on corporate bank loan financing. The dependent variables are total bank loan ratio (BankLoanRatio), and the natural logarithm of 1 plus total bank loan size (lnBankLoan), respectively. Veto is an indicator equal to 1 if firm i has ever experienced a veto during the overall period (2010– 2023), and 0 otherwise. Veto×Post is an indicator equal to 1 for firm-year observations after firm i’s first shareholder meeting proposal vetoes, and 0 otherwise. Variables are defined in detail in Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered by firm. t-statistics in parentheses.<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

## PDF 第 15 页

effect to vary across years within the seven-year window surrounding the first veto. The China Finance modified model is specified as Eq. (3): Review

International BankLoan<sub>it</sub> = α + β<sub>1</sub>·Veto·Pre2<sub>it</sub> + β<sub>2</sub>·Veto·Pre1<sub>it</sub> + β<sub>3</sub>·Veto·Current<sub>it</sub>

+ β<sub>4</sub>·Veto·Post1<sub>it</sub> + β<sub>5</sub>·Veto·Post2<sub>it</sub> + β<sub>6</sub>·Veto·Post3<sub>it</sub> + γ<sup>0</sup>Z<sub>it</sub> + Firm<sub>i</sub>

+ Year<sub>t</sub> + εit

(3)

where the indicator variables Pre2, Pre1, Current, Post1, Post2; and Post3 equal 1 if the firm-year (i, t) falls two years before, one year before, the veto year, one year after, two years after, and three years after the first veto, respectively. The omitted benchmark period is three years before the veto (Pre3<sub>it</sub>). Since the model includes firm and year fixed effects, it does not include the main effects of Veto and the event-time indicators. The coefficients on the interaction terms between Veto and indicators Pre2, Pre1, Current, Post1, Post2; and Post3 trace the dynamic effects of vetoes on bank loan financing around minority veto events relative to the pre-veto benchmark. Results from Eq. (3) are reported in Table 5 and plotted in Figure 2. The coefficients on Veto·Pre2 and Veto·Pre1 are statistically insignificant, irrespective of bank loan outcome measures, indicating no evidence of differential pre-trends between treatment and control firms. By contrast, the coefficients from the veto year onward are generally negative, and the adverse effects become more pronounced in the post-veto periods. These results support the parallel trend assumption and strengthen the interpretation that vetoes are followed by a contraction in bank credit.

### 5.4 Addressing endogeneity concerns and robustness checks

### 5.4.1 Instrumental variable estimation. Following Andrei et al. (2023), we employ

shareholder turnout at general meetings as an instrument for minority vetoes and estimate two-stage least squares (2SLS) regressions. Turnout<sub>it</sub> is calculated as 100 times the average number of shareholders and shareholder representatives attending general meetings, scaled by the total number of A-share common shareholders of firm i in year t [13]. For brevity, Turnout<sub>it</sub> equals 100 times the number of attendees scaled by the breadth of ownership. The intuition is straightforward: higher turnout facilitates shareholders’ information aggregation, exchange and coordination in casting votes (Ezzamel et al., 2020), increasing the likelihood that insider proposals infringing upon their interests are vetoed. This is especially relevant for the A-share market, which is dominated by small retail investors, who are relatively unsophisticated and often unable to cast informed and influential votes independently. However, turnout is generally not a metric considered by banks when assessing a firm’s creditworthiness. Chinese banks primarily evaluate borrowers based on financial performance, collateral, and regulatory considerations, rather than voting participation.

Table 6, Panel A reports the IV estimates using the full sample, where VetoDum<sub>it</sub> is instrumented by Turnout<sub>it</sub>. Column (1) reports the first-stage results and shows that shareholder turnout strongly predicts vetoes (coefficient 5 0.202, t 5 12.109). Instrument diagnostics imply strong identification: the excluded-instrument F-statistic is 146.62; the Kleibergen-Paap rk LM statistic is 118.35 (p < 0.001); the Cragg-Donald Wald F-statistic is 830.10; and the Kleibergen-Paap Wald rk F-statistic is 146.62. Columns (2) and (3) report the second-stage estimates. The coefficient on the instrumented VetoDum is−0.046 (t 5−2.664) for BankLoanRatio and−2.854 (t 5−2.222) for lnBankLoan, indicating that vetoes significantly reduce bank loans. Overall, the IV evidence supports the baseline findings.

### 5.4.2 Stacked difference-in-differences design. Following Cengiz et al. (2019) and Wing

et al. (2024), we further adopt the stacked DID design to address potential biases in traditional staggered DID settings and those arising from repeated vetoes. We construct cohort-specific

## PDF 第 16 页

Table 5. PSM – DID: parallel trend assumption

CFRI

Pre−match Post−match

```text
                   (1)                 (2)              (3)                 (4)
                   BankLoanRatio       lnBankLoan       BankLoanRatio       lnBankLoan
Veto×Pre2          −0.005              −0.298           −0.016              −0.374
                   (−1.084)            (−1.043)         (−1.586)            (−0.629)
Veto×Pre1          −0.006              −0.169           −0.012              −0.067
                   (−1.306)            (−0.615)         (−1.273)            (−0.118)
Veto×Current       −0.011**            −0.490*          −0.026***           −0.600
                   (−2.508)            (−1.793)         (−3.089)            (−1.628)
Veto×Post1         −0.011**            −0.343           −0.026***           −0.573
                   (−2.516)            (−1.238)         (−2.747)            (−1.358)
                         **                  **               ***                **
Veto×Post2         −0.011              −0.589           −0.030              −1.119
                   (−2.435)            (−2.002)         (−2.774)            (−2.191)
                         **                  *                ***                 ***
Veto×Post3         −0.009              −0.598           −0.029              −1.475
                   (−1.989)            (−1.951)         (−2.693)            (−3.028)
                       ***                 ***              ***                 ***
Size               0.017               2.188            0.021               2.086
                   (12.080)            (26.505)         (4.877)             (11.407)
SOE                −0.004              −0.418**         0.011               0.014
                   (−1.198)            (−2.137)         (0.958)             (0.028)
Top1               0.000***            0.004            0.001***            0.017
                   (4.491)             (0.817)          (3.155)             (1.377)
Growth             −0.006***           0.245***         −0.005*             −0.041
                   (−4.627)            (3.196)          (−1.648)            (−0.275)
                       ***                  ***             ***                 ***
Leverage           0.415               11.061           0.420               9.538
                   (72.461)            (31.199)         (25.085)            (10.985)
ROA                −0.072***           −0.162           −0.052**            2.632**
                   (−7.272)            (−0.232)         (−2.051)            (2.002)
                         ***                 ***              *                   ***
CashRatio          −0.034              −8.746           −0.029              −8.850
                   (−7.450)            (−19.681)        (−1.773)            (−7.073)
                       ***                 ***              ***                 *
PPE                0.094               3.027            0.056               2.034
                   (12.349)            (6.622)          (2.698)             (1.867)
Return             −0.001              −0.068           0.000               −0.134
                   (−1.503)            (−0.932)         (0.088)             (−0.810)
Dividend           −0.002              −0.101           −0.003              −0.018
                   (−1.308)            (−1.212)         (−0.872)            (−0.094)
                         ***                  ***             ***                  ***
_cons              −0.440              −35.966          −0.513              −32.820
                   (−13.880)           (−19.666)        (−5.478)            (−8.068)
Firm FE            Yes                 Yes              Yes                 Yes
Year FE            Yes                 Yes              Yes                 Yes
N                  36,518              36,518           5,854               5,854
Adjusted-R2        0.799               0.629            0.789               0.642
```

Note(s): To ensure the validity of PSM-DID estimation and capture the dynamic effects of vetoes, we conduct parallel trends assumption test. We estimate the following model: BankLoanit = α + β<sub>1</sub>Veto·Pre2it + β<sub>2</sub> Veto·Pre1it + β<sub>3</sub>Veto·Currentit + β<sub>4</sub>Veto·Post1it + β<sub>5</sub>Veto·Post2it + β<sub>6</sub>Veto·Post3it + γ<sup>0</sup>Zit + δi + λt + εit where Veto·Pre3it is omitted as the benchmark period in the model, and the coefficients β<sub>1</sub> through β<sub>6</sub> denote the impact of vetoes relative to the baseline period. We include firm (wi) and year fixed effects (λt) in the specification. Variable definitions are shown in Appendix 1. All continuous variables are winsorized at the 1st

*

and 99th percentiles. Standard errors are clustered by firm. t-statistics in parentheses. p < 0.1,

** ***

p < 0.05, p < 0.01

event windows centered on each firm’s first veto year and stacking them into a single dataset. In each cohort, firms experiencing a veto are treated firms, while firms that never have a veto during the sample period serve as control firms. The stacked sample is restricted to a seven-year window around the first vetoes. The specification includes firm-by-cohort and year-by-cohort fixed effects, and standard errors are clustered at the firm level. Table 6, Panel B shows

## PDF 第 17 页

China Finance

Review

International

–

– –

– –

– –

```text
–      –                                                –      –
```

– – – – – –

```text
–      –                                                –
```

Figure 2. Dynamic effects of vetoes (TWFE model)

that coefficients on Veto×Post are still negative and statistically significant across bank loan outcomes. The corresponding event-time estimates and parallel-trends evidence are plotted in

Figure 3.

### 5.4.3 Other robustness check. We conduct several additional robustness checks. First,

following Borusyak et al. (2024), we implement the DID imputation estimator to re-estimate the effects of vetoes under staggered treatment timing. The imputation DID approach uses not-yet-treated observations to construct counterfactual outcomes in the absence of vetoes and then imputes untreated potential outcomes for treated firms, thereby mitigating biases from TWFE estimators under heterogeneous treatment effects. We find that the post-veto effects on total bank loans remain negative and statistically significant. Second, we perform placebo tests to ensure that corporate bank loan accessibility is unaffected in the absence of vetoes. The sample used for placebo tests includes treatment firms in the pre-veto period and their matched control firms. We randomly assign the interaction term Veto×Post and re-estimate Eq. (2), repeating this procedure 500 times to generate the distribution of placebo DID coefficients. Figure 4 shows that the placebo coefficient estimates are centered around zero, with no significant deviations, suggesting our main results are unlikely to be driven by random fluctuations or spurious correlations. Third, we use an alternative measure of bank loan financing, LoanRatio, defined as total bank loans scaled by total liabilities, instead of total assets. The results remain qualitatively unchanged, suggesting that our conclusions are not sensitive to the scaling choice in the dependent variable. Finally, we narrow the event window to a shorter [−1,+1] window around the first veto. The results from these additional tests remain qualitatively unchanged [14].

### 6. Additional analyses

### 6.1 Differential effects of special vs routine vetoed proposals

We first explore whether the effect of vetoes varies across different proposal types. As noted earlier, shareholder-meeting proposals are classified as either special or ordinary (routine) resolutions. Special resolutions typically involve major corporate transactions and structural changes, including M&As, private placements, convertible bond issuances, RPTs, intercorporate loans, share repurchases, equity incentive plans, and charter amendments.

## PDF 第 18 页

Table 6. Addressing endogeneity concerns and robustness check

CFRI

Panel A: Instrumental variable estimation

First stage Second stage

```text
(1)                    (2)                         (3)
VetoDumit              BankLoanRatioit             lnBankLoanit
```

Turnoutit 0.202<sup>***</sup>

(12.109)

```text
VetoDumit                                      −0.046***                   −2.854**
                                               (−2.664)                    (−2.222)
Size                    −0.004*                0.017***                    2.224***
                        (−1.799)               (19.797)                    (33.833)
SOE                     0.015**                0.000                       −0.378**
                        (2.420)                (0.031)                     (−2.121)
Top1                    −0.001***              0.000***                    0.003
                        (−3.776)               (3.493)                     (0.730)
Growth                  −0.000***              −0.000**                    −0.000
                        (−3.234)               (−2.299)                    (−0.115)
                             ***                    ***                        ***
Leverage                0.026                  0.392                       9.862
                        (2.727)                (107.537)                   (36.277)
ROA                     −0.016                 0.009*                      1.389***
                        (−1.254)               (1.941)                     (3.945)
CashRatio               −0.008                 −0.044***                   −8.632***
                        (−0.805)               (−9.893)                    (−26.140)
PPE                     0.006                  0.099***                    3.336***
                        (0.492)                (19.820)                    (8.936)
Return                  −0.002                 −0.003***                   −0.012
                        (−1.451)               (−3.975)                    (−0.209)
Dividend                −0.006**               −0.008***                   −0.234***
                        (−2.265)               (−7.443)                    (−2.906)
Firm FE                 Yes                    Yes                         Yes
Year FE                 Yes                    Yes                         Yes
N                       39,027                 39,027                      39,027
Adjusted-R2             0.022                  0.279                       0.025
```

F test of excluded instruments: 146.62 Underidentification test (Kleibergen-Paap rk LM statistic): Chi-sq(1) 5 118.35 p-val 5 0.0000 Weak identification test (Cragg-Donald Wald F statistic): 830.10 Kleibergen-Paap Wald rk F statistic 146.62 Hansen J statistic (overidentification test of all instruments): 0.000 (equation exactly identified)

Panel B: Stacked DID estimator

```text
                     (1)               (2)             (3)               (4)
                     BankLoanRatio     lnBankLoan      ShortLoanRatio    LongLoanRatio
                           ***               *              **                 **
Veto×Post            −0.014            −0.500          −0.013            −0.004
                     (−2.873)          (−1.887)        (−2.363)          (−1.970)
                         ***               ***             *                 ***
Size                 0.020             1.586           0.009             0.022
                     (3.864)           (13.712)        (1.732)           (10.553)
SOE                  −0.025**          0.034           −0.045***         0.001
                     (−2.321)          (0.133)         (−3.363)          (0.202)
Top1                 −0.001*           −0.027***       −0.001**          −0.000
                     (−1.926)          (−3.048)        (−2.273)          (−0.858)
Growth               −0.000            −0.007          −0.000            0.000
                     (−1.183)          (−1.443)        (−0.793)          (0.278)
                         ***               ***             ***               ***
Leverage             0.406             9.541           0.184             0.100
                     (17.592)          (11.376)        (9.066)           (12.483)
```

## PDF 第 19 页

Table 6. Continued China Finance

Review Panel B: Stacked DID estimator International

```text
                     (1)               (2)             (3)               (4)
                     BankLoanRatio     lnBankLoan      ShortLoanRatio    LongLoanRatio
ROA                  −0.007            0.572           0.031             −0.011
                     (−0.383)          (0.577)         (1.164)           (−1.417)
CashRatio            −0.018            −12.366***      −0.072***         −0.004
                     (−1.208)          (−8.744)        (−3.178)          (−0.594)
                         ***               ***                               ***
PPE                  0.071             2.257           −0.021            0.055
                     (3.049)           (3.499)         (−0.810)          (3.935)
Return               −0.004*           −0.277          −0.006            −0.000
                     (−1.937)          (−1.574)        (−1.643)          (−0.202)
Dividend             −0.000            0.025           −0.010**          0.007***
                     (−0.087)          (0.110)         (−2.325)          (3.466)
                           ***                ***                              ***
_cons                −0.439            −19.918         −0.005            −0.495
                     (−3.915)          (−8.184)        (−0.050)          (−10.608)
Firm 3 Cohort FE     Yes               Yes             Yes               Yes
Year 3 Cohort FE     Yes               Yes             Yes               Yes
N                    7,054             7,054           7,054             7,054
Adjusted-R2          0.813             0.368           0.662             0.722
```

Note(s): Panel A reports the results of instrumental variable (IV) estimations using full sample. VetoDumit is an indicator equal to 1 if firm i experiences a veto in year t, and 0 otherwise. The instrument Turnoutit is the average number of shareholders and shareholder representatives attending the shareholder meetings, scaled by the total number of A-share shareholders of firm i in year t. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered by firm. t-statistics in parentheses.<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01. Following Cengiz et al. (2019) and Wing et al. (2024), Panel B presents the stacked difference-in-differences (DID) estimates constructed from the PSM-matched sample. Veto×Post is an indicator equal to one for years following firm i’s first veto of shareholder meeting proposals, and 0 otherwise. The sample is restricted to a symmetric three-year window around the first vetoes (t−3 to t+3). The stacked DID specifications include firm-by-cohort and year-by-cohort fixed effects. Standard errors are clustered at the firm level. All continuous variables are winsorized at the 1st and 99th percentiles. t-statistics in parentheses.<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

Such resolutions require approval by at least two-thirds of the voting rights represented at the general meeting. In contrast, routine resolutions pertain to regular governance and reporting matters, such as approval of financial statements, work reports of the board of directors and supervisory board, annual budget plans, and auditor appointments, which pass with a simple majority of the voting rights present at the meeting. Special3Post<sub>it</sub> (Routine3Post<sub>it</sub>) is an indicator equal to one for the years after firm i’s first veto of special (routine) proposals, and 0 otherwise. Panel A of Table 7 reports results for the PSM-matched sample. Columns (1)–(2) report vetoes against special proposals, whereas Columns (3)–(4) focus on vetoes of routine proposals. The coefficient on Special3Post is negative and statistically significant for bank loan proxies (−0.020, t 5−3.995 for BankLoanRatio; and−0.754, t 5−2.420 for lnBankLoan), indicating a pronounced contraction in bank credit following special proposal vetoes.

### 6.2 Differential effects on short-term vs. long-term bank loans

We next examine whether vetoes reshape firms’ debt maturity structure. The dependent variables are ShortLoanRatio and LongLoanRatio, measured as the amounts of short-and long-term bank loans scaled by total assets, respectively. Panel B of Table 7 reports PSM- DID estimates using the seven-year window around the first vetoes (t−3 to t+3). The regression results indicate that vetoes adversely affect bank credit across maturities. Specifically, the coefficient on Veto×Post is negative and statistically significant for both short- and long-term loans. The effect is more pronounced for short-term loans: Veto×Post

## PDF 第 20 页

CFRI

–

– –

– –

```text
–      –                                       –     –
```

–

– – –

– –

```text
–     –                                        –      –
```

Figure 3. Dynamic effects of vetoes (stacked DID estimations)

equals−0.011 (t 5−2.587) for ShortLoanRatio and−0.811 (t 5−2.215) for lnShortLoan. For long-term borrowing, the corresponding estimates remain negative but are smaller in magnitude, with Veto×Post equal to−0.007 (t 5−2.206) for LongLoanRatio and−0.748 (t 5−1.774) for lnLongLoan. Taken together, these findings suggest that banks respond to vetoes by tightening credit supply, with the adjustment disproportionately concentrated in short-term lending.

There are two possible explanations for this pattern. First, in China’s relationship-oriented credit market, long-term loan contracts rely heavily on well-established bank-borrower relationships (Firth et al., 2009; Chen et al., 2010; Guo et al., 2023). By contrast, short-term loans are based more on commercial judgments due to their frequent renewals or refinancing and thus are sensitive to perceived changes in default risk caused by governance changes. In this vein, banks may adjust loan conditions and covenants immediately to reduce their risk exposure in response to negative governance signals, such as minority vetoes. Second, special proposals typically involve consequential corporate matters (i.e. intercorporate loans and major restructurings) that heighten the risk of infringement of minority shareholder interests. A veto against such proposals signals acute underlying operational issues or governance failures within the firm, prompting banks to reassess borrower firms’ creditworthiness.

### 6.3 The informativeness of dissenting votes

Several studies document the informational value of shareholder dissenting votes (e.g. Andrei et al., 2023; Li, 2021; Sauerwald et al., 2016). For example, higher voting dissent is associated with more negative market reactions (Brochet et al., 2021; Cheng et al., 2025), higher investment efficiency (Cao et al., 2024), adverse director labor-market consequences (Aggarwal et al., 2019), greater dividend payouts (Lin et al., 2023), and improved audit quality (Purohit and Desai, 2025). As discussed above in Section 2, the CSRC’s 2014 revision of the Rules for Shareholders’ Meetings of Listed Companies mandated the separate counting and disclosure of minority shareholders’ votes on material resolutions affecting their interests. This regulatory innovation signals a paradigm shift from treating minority shareholder voting as a mere procedural formality to recognizing its substantive governance value, thereby providing an opportunity to assess whether dissenting votes convey incremental information to banks.

## PDF 第 21 页

China Finance

Review

International

–

– –

Figure 4. Placebo tests: randomly assigned vetoes. Note: This figure reports the results of placebo tests. The sample used for placebo tests includes the treatment firms in the period before the first minority shareholder vetoes and the control firms in the matched sample. We randomly assign the interaction term Veto×Post and re-estimate Eq. (2). We perform 500 iterations of this random assignment to generate the distribution of coefficient estimates for the placebo DID variable

Following Aggarwal et al. (2019), we calculate Dissent as the average percentage of dissenting votes (votes against and abstentions) cast by minority shareholders across all insider proposals at firm i’s annual and extraordinary general meetings in year t. Panel C of Table 7 reports the results. Dissent is negatively associated with bank loan financing. Specifically, the coefficients on Dissent are significantly negative when the dependent variables are BankLoanRatio (−0.001, t 5−2.204), LoanRatio (−0.002, t 5−3.040), and lnBankLoan (−0.054, t 5−2.689). The results further indicate that the decline in bank lending is concentrated in short-maturity credit: Dissent is significantly negative for lnShortLoan (−0.055, t 5−2.278) but statistically insignificant for lnLongLoan (−0.025, t 5−0.940). These findings collectively suggest that minority dissent signals incremental risk perceptions to lenders. The stronger sensitivity of short-term borrowing aligns with banks’ tendency to adjust the most flexible component of their loan portfolios in response to governance-related risks.

## PDF 第 22 页

Table 7. Additional analyses

CFRI

Panel A. Types of vetoed proposals

```text
                    (1)                 (2)               (3)                  (4)
                    BankLoanRatio       lnBankLoan        BankLoanRatio        lnBankLoan
Special3Post        −0.020***           −0.754**
```

(−3.995) (−2.420)

```text
Routine3Post                                              −0.006*              −0.587**
```

(−1.730) (−2.200)

```text
                        ***                  ***               ***                 ***
Size                0.021               2.090             0.007                1.797
                    (4.846)             (11.424)          (4.365)              (21.329)
SOE                 0.010               0.016             −0.010***            −0.390*
                    (0.924)             (0.032)           (−2.943)             (−1.942)
                        ***                                     ***                  ***
Top1                0.001               0.017             −0.000               −0.031
                    (3.135)             (1.351)           (−4.075)             (−4.780)
Growth              −0.005              −0.041            0.000                0.586**
                    (−1.632)            (−0.276)          (0.026)              (2.571)
                        ***                  ***               ***                  ***
Leverage            0.420               9.549             0.423                12.151
                    (25.165)            (10.996)          (39.836)             (19.388)
                          **                 *                  ***                  **
ROA                 −0.052              2.572             −0.114               −3.441
                    (−2.060)            (1.957)           (−4.169)             (−2.025)
                          *                   ***               ***                   ***
CashRatio           −0.028              −8.806            −0.080               −11.419
                    (−1.714)            (−7.032)          (−6.247)             (−11.333)
                        ***                  *                 ***                 *
PPE                 0.056               2.004             0.115                1.179
                    (2.701)             (1.838)           (9.693)              (1.820)
Return              0.000               −0.135            0.000                0.139
                    (0.111)             (−0.818)          (0.142)              (0.663)
Dividend            −0.003              −0.012            0.002                0.096
                    (−0.845)            (−0.061)          (0.469)              (0.486)
                         ***                   ***              ***                   ***
_cons               −0.511              −32.945           −0.180               −25.784
                    (−5.476)            (−8.096)          (−5.633)             (−14.753)
Firm FE             Yes                 Yes               Yes                  Yes
Year FE             Yes                 Yes               Yes                  Yes
N                   5,854               5,854             5,854                5,854
Adjusted-R2         0.789               0.642             0.558                0.385
```

Panel B. Debt maturity structure

```text
                  (1)                   (2)               (3)                  (4)
                  ShortLoanRatio        lnShortLoan       LongLoanRatio        lnLongLoan
                        ***                  **                 **                   *
Veto×Post         −0.011                −0.811            −0.007               −0.748
                  (−2.587)              (−2.215)          (−2.206)             (−1.774)
                                            ***               ***                  ***
Size              0.001                 2.231             0.021                3.769
                  (0.206)               (10.061)          (7.634)              (15.110)
SOE               −0.015*               −0.687            0.020***             1.564**
                  (−1.649)              (−1.225)          (2.954)              (2.141)
Top1              0.000                 0.004             0.000**              0.028
                  (1.469)               (0.266)           (2.265)              (1.476)
Growth            −0.000                −0.003            0.000*               −0.003
                  (−0.975)              (−1.268)          (1.660)              (−1.296)
                       ***                  ***               ***                  ***
Leverage          0.245                 7.666             0.107                9.387
                  (13.607)              (7.846)           (8.963)              (7.071)
ROA               0.030                 3.702***          0.026*               3.658*
                  (1.335)               (5.001)           (1.670)              (1.814)
CashRatio         −0.031**              −8.850***         −0.004               −4.442***
                  (−2.183)              (−6.781)          (−0.335)             (−3.175)
PPE               −0.024                0.335             0.056***             1.292
                  (−1.395)              (0.264)           (3.213)              (0.893)
```

## PDF 第 23 页

Table 7. Continued China Finance

Review Panel B. Debt maturity structure International

```text
                  (1)                   (2)               (3)                  (4)
                  ShortLoanRatio        lnShortLoan       LongLoanRatio        lnLongLoan
Return            −0.005**              −0.495**          0.001                −0.267
                  (−2.294)              (−2.509)          (0.310)              (−1.091)
Dividend          −0.009***             −0.273            −0.000               −0.194
                  (−3.046)              (−1.220)          (−0.034)             (−0.674)
                                              ***               ***                   ***
_cons             −0.013                −35.209           −0.507               −77.276
                  (−0.156)              (−7.209)          (−7.990)             (−14.008)
Firm FE           Yes                   Yes               Yes                  Yes
Year FE           Yes                   Yes               Yes                  Yes
N                 5,854                 5,854             5,854                5,854
Adjusted-R2       0.722                 0.599             0.678                0.622
```

Panel C. The informativeness of dissenting votes

```text
              (1)                (2)           (3)             (4)             (5)
              BankLoanRatio      LoanRatio     lnBankLoan      lnShortLoan     lnLong Loan
                    **                 ***           ***             **
Dissent       −0.001             −0.002        −0.054          −0.055          −0.025
              (−2.204)           (−3.040)      (−2.689)        (−2.278)        (−0.940)
                   ***               ***           ***             ***             ***
Size          0.019              0.044         2.455           2.430           3.799
              (7.959)            (9.444)       (19.265)        (17.166)        (21.458)
SOE           −0.001             −0.019**      −0.233          −0.492*         0.301
              (−0.241)           (−2.086)      (−0.916)        (−1.712)        (0.758)
Top1          0.000              0.001**       0.010           0.013           −0.005
              (1.311)            (2.266)       (1.196)         (1.444)         (−0.464)
                    ***                ***         **                              *
Growth        −0.007             −0.011        0.238           0.100           0.220
              (−5.364)           (−3.901)      (2.544)         (0.931)         (1.797)
                   ***               ***            ***             ***             ***
Leverage      0.405              0.324         10.949          11.416          13.759
              (42.573)           (17.955)      (20.027)        (19.211)        (21.002)
                    ***                ***           *               **
ROA           −0.058             −0.071        −1.528          −2.008          −0.892
              (−5.310)           (−3.128)      (−1.845)        (−2.275)        (−0.874)
                    ***                ***           ***             ***             ***
CashRatio     −0.020             −0.115        −7.403          −6.989          −3.381
              (−3.068)           (−7.256)      (−11.045)       (−10.217)       (−5.276)
                   ***               ***           ***             ***             ***
PPE           0.101              0.190         2.994           2.106           5.108
              (7.518)            (7.200)       (4.427)         (2.744)         (5.544)
Return        0.000              0.000         0.085           0.080           0.063
              (0.168)            (0.048)       (1.104)         (0.952)         (0.676)
Dividend      −0.003**           −0.004        0.006           0.074           0.056
              (−2.191)           (−1.176)      (0.056)         (0.660)         (0.408)
                    ***                ***            ***             ***             ***
_cons         −0.481             −0.870        −42.343         −43.196         −80.153
              (−8.853)           (−8.320)      (−14.712)       (−13.505)       (−20.359)
Firm FE       Yes                Yes           Yes             Yes             Yes
Year FE       Yes                Yes           Yes             Yes             Yes
N             29,977             29,977        29,977          29,977          29,977
Adj-R2        0.812              0.694         0.632           0.602           0.628
```

Panel D. Collateral requirements and credit loans

Collateral Credit

```text
                (1)          (2)          (3)          (4)          (5)          (6)
Veto×Post       0.507***                               −0.785***
                (2.966)                                (−3.451)
Special3Post                 0.463***                               −0.741***
                             (2.652)                                (−3.116)
```

## PDF 第 24 页

Table 7. Continued

CFRI

Panel D. Collateral requirements and credit loans

Collateral Credit

```text
                (1)          (2)          (3)          (4)          (5)          (6)
Routine3Post                              0.592                                  −1.023**
                                          (1.489)                                (−2.232)
                      *            *                       ***          ***          ***
Size            −0.144       −0.137       −0.117       1.226        1.216        1.229
                (−1.768)     (−1.689)     (−1.459)     (9.864)      (9.788)      (9.881)
SOE             0.267        0.271        0.265        0.439        0.429        0.462
                (1.030)      (1.048)      (1.023)      (1.381)      (1.352)      (1.473)
Top1            0.001        0.001        0.001        0.013        0.013        0.014
                (0.205)      (0.187)      (0.086)      (1.452)      (1.493)      (1.549)
Growth          −0.008       −0.009       −0.023       −0.089       −0.087       −0.077
                (−0.084)     (−0.091)     (−0.233)     (−0.753)     (−0.732)     (−0.655)
                      ***          ***          ***        ***          ***          ***
Leverage        −2.944       −2.949       −2.927       3.351        3.318        3.256
                (−6.798)     (−6.812)     (−6.774)     (6.168)      (6.123)      (6.032)
ROA             −1.239       −1.240       −1.383*      0.992        1.010        1.005
                (−1.487)     (−1.489)     (−1.662)     (1.065)      (1.086)      (1.085)
                    ***          ***          ***            *            *            *
CashRatio       2.432        2.423        2.480        −1.322       −1.286       −1.273
                (3.781)      (3.770)      (3.853)      (−1.745)     (−1.702)     (−1.685)
PPE             −0.363       −0.368       −0.439       0.199        0.181        0.319
                (−0.664)     (−0.673)     (−0.806)     (0.268)      (0.244)      (0.431)
Return          0.014        0.013        0.023        −0.140       −0.141       −0.143
                (0.165)      (0.160)      (0.273)      (−1.449)     (−1.455)     (−1.485)
Dividend        0.127        0.124        0.112        0.032        0.027        0.038
                (1.061)      (1.033)      (0.938)      (0.218)      (0.186)      (0.260)
Firm FE         Yes          Yes          Yes          Yes          Yes          Yes
Year FE         Yes          Yes          Yes          Yes          Yes          Yes
N               2,829        2,829        2,829        2,301        2,301        2,301
Pesudo-R2       0.055        0.055        0.052        0.147        0.146        0.143
```

Panel E. Bank loan pricing (interest rates)

Interest

```text
                              (1)                      (2)                       (3)
Veto×Post                     0.003**
```

(2.000)

```text
Special3Post                                           0.004**
```

(2.224)

```text
Routine3Post                                                                     −0.002
```

(−1.040)

```text
Size                          −0.001*                  −0.001                    −0.001*
                              (−1.664)                 (−1.619)                  (−1.862)
SOE                           0.003                    0.003                     0.003
                              (0.857)                  (0.855)                   (0.866)
Top1                          −0.000                   −0.000                    −0.000
                              (−0.081)                 (−0.068)                  (−0.129)
Growth                        0.000                    0.000                     0.000
                              (0.469)                  (0.454)                   (0.413)
Leverage                      0.006**                  0.006**                   0.006**
                              (2.008)                  (2.004)                   (2.114)
ROA                           −0.002                   −0.002                    −0.002
                              (−0.327)                 (−0.330)                  (−0.294)
CashRatio                     −0.003                   −0.003                    −0.003
                              (−0.544)                 (−0.560)                  (−0.497)
PPE                           −0.001                   −0.001                    −0.001
                              (−0.181)                 (−0.178)                  (−0.261)
```

## PDF 第 25 页

Table 7. Continued China Finance

Review Panel E. Bank loan pricing (interest rates) International

Interest

```text
                              (1)                      (2)                       (3)
Return                        −0.001*                  −0.001*                   −0.001*
                              (−1.709)                 (−1.725)                  (−1.650)
Dividend                      0.001                    0.001                     0.001
                              (0.920)                  (0.930)                   (0.906)
_cons                         0.023                    0.023                     0.027*
                              (1.561)                  (1.510)                   (1.825)
Firm FE                       Yes                      Yes                       Yes
Year FE                       Yes                      Yes                       Yes
N                             3,409                    3,409                     3,409
Adjusted-R2                   0.150                    0.151                     0.147
```

Note(s): Panel A examines the heterogeneous effects of the type of vetoed proposals on bank loan financing. Speical3Post<sub>it</sub> ðRoutine3PostitÞ is an indicator equal to 1 for the years after firm i’s first veto of special (routine) proposals at shareholder meetings, and 0 otherwise. The sample is restricted to the three-year window around the firm’s first special (routine) veto (i.e. t−3 to t+3) and is based on the PSM-matched sample. Panel B tests the effect of vetoes on debt maturity structure. Dependent variables are ShortLoanRatio and LongLoanRatio calculated by the amount of short (long)-term loans, scaled by total assets. Veto×Post is an indicator equal to 1 for firm-year observations after firm i’s first veto of shareholder meeting proposals, and 0 otherwise. The sample is restricted to the three-year window around the first veto (i.e. t−3 to t+3) and is based on the PSM-matched sample. Panel C analyzes whether the intensity of dissenting votes contains additional information for banks in their lending decisions. BankLoanRatiois the ratio of bank loans to total assets. LoanRatiois the ratio of bank loans to total liabilities. Dissent is the average percentage of dissenting votes (against and abstain) cast by minority shareholders across all proposals voted on during firm i’s annual and extraordinary general meetings in year t. Note that systematic data on minority voting outcomes became available only after 2014 (include) due to the mandatory adoption of the separate vote count and disclosure mechanism for minority shareholder votes. Panel D examines how vetoes affect the likelihood of pledging collateral for loans and the likelihood of obtaining credit loans. Collateral is an indicator equal to 1 if firm i pledges collateral for loans in year t, and 0 otherwise. Credit is an indicator equal to 1 if firm i receives credit loans in year t, and 0 otherwise. Veto×Post is an indicator equal to 1 for firm-year observations after firm i’s first veto of shareholder meeting proposals, and 0 otherwise. Speical3Post<sub>it</sub> ðRoutine3PostitÞ is an indicator equal to 1 for the years after firm i’s first veto of special (routine) proposals, and 0 otherwise. The sample is restricted to the three-year window around the first veto (t−3 to t+3) and is based on the PSM-matched sample. We adopt logit regressions and control for firm and year fixed effects. Panel E examines how vetoes affect bank loan pricing. Veto×Post is an indicator equal to 1 for firm-year observations after firm i’s first veto of shareholder meeting proposals, and 0 otherwise. Interest is the loan-amount-weighted average annual interest rate of all newly announced bank loans for

P

LoanAmountitj3InterestRateitj j

```text
firm i in year t, calculated as. Interest =  P       . where j indexes all newly announced loan
```

it

LoanAmountitj

j

facilities of firm i in year t. The sample is restricted to the three-year window around the first veto (t−3 to t+3). Columns (1) and (2) are based on the full sample and PSM-matched sample, respectively. Variables are defined in the Appendix 1 and winsorized at the 1st and 99th percentiles. Standard errors are clustered by firm. t-statistics in parentheses.<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

### 6.4 Collateral, unsecured credit and bank loan pricing

In this subsection, we investigate whether target firms face tighter non-price and price lending terms after experiencing vetoes. Following prior literature in bank loan contracting (e.g., Chen et al., 2026; Ke et al., 2024; Liu and Wu, 2023), we introduce three outcome variables. Collateral is an indicator equal to 1 if firm i pledges collateral for bank loans in year t, and 0 otherwise. Credit is an indicator equal to 1 if firm i obtains unsecured credit loans in year t, and 0 otherwise. Interest is the loan-amount-weighted average annual interest rate of all newly announced loan facilities for firm i in year t. The data are collected and cross-verified from the CSMAR and RESSET databases. Panel D of Table 7 presents logit estimates for Collateral and Credit using the post-matched sample, controlling for firm and year fixed effects. Columns

## PDF 第 26 页

(1)–(3) present estimations for the likelihood of pledging collateral for loans. In column (1),

CFRI

Veto×Post is significantly positive at the 1% level (0.507, t 5 2.966), indicating that banks are more likely to demand collateral from borrowers after vetoes. Columns (2)–(3) differentiate between veto types. The coefficient on Special 3 Post is positive and significant at the 1% level (0.463, t 5 2.652), whereas the coefficient on Routine 3 Post is insignificant (0.592, t 5 1.489). Thus, the tighter collateral requirement is primarily driven by vetoes of special resolutions. Columns (4)–(6) present results for the likelihood of obtaining unsecured credit. In Column (4), Veto×Post is negative and significant at the 1% level (−0.785, t 5−3.451), indicating that firms are less likely to receive credit loans after a veto. When veto types are separated, both Special 3 Post (−0.741, t 5−3.116) and Routine 3 Post (−1.023, t 5− 2.232) are significantly negative, indicating reduced access to unsecured credit loans after both types of vetoes. Finally, Panel E examines the effect of vetoes on bank loan pricing, differentiating by proposal type. It shows that vetoes are associated with higher borrowing costs. Specifically, the coefficient on Veto×Post is positive and significant at the 5% level in column (1) (0.003, t 5 2.000). When focusing on special proposal vetoes, as indicated by Special 3 Post in column (2) (0.004, t 5 2.224), the effect remains positive and significant. By contrast, routine proposal vetoes are not associated with a statistically significant change in loan interest rates. Taken together, these findings suggest that banks respond to governance disruptions revealed by vetoes, particularly those involving economically consequential proposals, by charging higher interest rates.

### 6.5 Mechanism analysis

We hypothesize that vetoes affect corporate loan financing through two channels relevant to bank lending decisions: perceived information risk and credit risk (Graham et al., 2008). Information risk reflects banks’ perception of uncertainty about the accuracy and reliability of corporate disclosures, whether financials or non-financials, used to assess a company’s creditworthiness. Credit risk refers to the likelihood that a firm will default on its financial obligations. On the one hand, vetoes against insider proposals reveal underlying conflicts of interest between the controlling and minority shareholders and highlight governance frictions surrounding major corporate decisions, thereby imposing reputational costs on insiders and raising banks’ concerns about borrower quality. On the other hand, pressure from minority vetoes may distort managerial incentives, encouraging earnings management and short-termism that increase operational uncertainty and weaken long-run fundamentals. Together, these channels elevate both information and credit risk, leading banks to reassess the firm’s creditworthiness.

### 6.5.1 Corporate information risk after vetoes. We examine whether the information risk of

target firms increases after vetoes relative to non-target firms. Following Gray et al. (2009), we proxy information risk using two measures: (1) the absolute value of discretionary accruals (AbsDisAcc), calculated by the modified Jones (1991) model; (2) the dispersion of analyst forecasts (Dispersion). Following Brown and Kim (1991) and Lys and Soo (1995), Dispersion is calculated as the absolute value of the difference between the median of analyst forecast and the true value, divided by the share price at the beginning of the year. Higher values of AbsDisAcc and Dispersion imply lower earnings quality and greater information asymmetry, thereby suggesting higher information risk. We estimate the following specification as Eq. (4):

AbsDisAcc<sub>it</sub>ðDispersion<sub>it</sub>Þ = a<sub>it</sub> + β Veto<sub>i</sub>3Post<sub>it</sub> + y<sup>0</sup>Z<sub>i</sub>;<sub>t</sub> + Firm FE + Year FE + ε<sub>i</sub>;<sub>t</sub> (4)

where AbsDisAcc<sub>it</sub> is the absolute value of discretionary accruals for firm i in year t, and Dispersion<sub>it</sub> denotes analyst forecast dispersion for firm i in year t. All regressions include firm and year fixed effects. The coefficient of interest is the interaction term Veto×Post. Panel A of Table 8 presents the results. Dependent variables in columns (1) and (2) are AbsDisAcc<sub>it</sub> and

## PDF 第 27 页

Dispersion<sub>it</sub>, respectively. Evidently, absolute discretionary accruals and analyst forecast China Finance dispersion of target firms significantly increase after vetoes, indicating an increase in Review information risk among target firms. International

### 6.5.2 Corporate credit risk after vetoes. We next investigate whether vetoes lead to an

increase in the credit risk of target firms. Specifically, we employ two proxies: Altman’s Z-score for financial distress and corporate credit ratings. To facilitate analysis, we convert letter-based ratings into numerical credit scores, assigning the highest value to the highest credit rating (i.e. AAA+ 5 21, AAA 5 20, AAA- 5 19, etc.). Thus, a one-unit decrease in the credit score reflects a downgrade by a single notch (e.g. from AAA + to AAA). Next, we calculate the average credit rating scores. The specification is specified as Eq. (5):

Zscore<sub>it</sub> ðCreditRating<sub>it</sub>Þ = a<sub>i</sub>;<sub>t</sub> + β Veto<sub>i</sub>3Post<sub>it</sub> + y<sup>0</sup>Z<sub>i</sub>;<sub>t</sub> + Firm FE + Year FE + ε<sub>i</sub>;<sub>t</sub> (5)

where Zscore<sub>it</sub> reflects a firm’s financial distress. Firms with a higher Z-score have a lower default risk. CreditRating<sub>it</sub> is the corporate credit rating of firm i in year t. The empirical results are presented in Panel B of Table 8. Target firms experience deteriorating financial conditions and credit downgrades in the post-veto period, regardless of proposal type, suggesting increased credit risk as a result of veto campaigns. These results align with prior studies documenting similar changes due to intensified shareholder-creditor conflicts in other activism settings.

### 6.6 Heterogeneity analysis

### 6.6.1 Firm with vs without state-owned Big 5 banks. Banks’ responses to vetoes may vary with

their risk exposure and tolerance levels. In this section, we investigate the heterogeneous effect of vetoes conditional on whether a company borrows from the state-owned Big 5 banks (the Big Five) [15]. The Big Five banks often balance corporate profitability with government policy objectives. Their lending decisions might be influenced by broader economic or political strategies rather than purely financial metrics (Berger et al., 2009; Chen et al., 2010). With strong government backing and a mandate that prioritize stability, the Big Five banks may be more tolerant of default risks, enabling them to absorb short-term disruptions and continue lending. In contrast, non-state-owned banks, which are more vulnerable to borrower governance issues, tend to be more cautious in extending credit after vetoes. To test this conjecture, we classify firms into two groups: those with at least one lending bank among the Big Five and those without. We define StateBank5 as an indicator equal to 1 if a firm’s lender includes at least one of the Big Five, and 0 otherwise. Table 9 reports the empirical results, with BankLoanRatio as the dependent variable. Column (1) shows that the coefficient on Veto×Post3StateBank5 is significantly positive, suggesting that firms with Big Five lenders experience a weaker adverse effect of vetoes on bank loan reductions.

### 6.6.2 Investor attention to general meetings. We further examine how investor attention to

general meetings (GMs) moderates the impact of vetoes on bank lending. We expect the effect of vetoes to be stronger when investor scrutiny is high, proxied by GM-related postings on China’s two official investor interaction platforms (IIPs), Hu Dong Yi and e Hu Dong [16]. GM-related online inquiries increase the visibility of investor communications, allowing disputes concerning vetoes to be disseminated rapidly and extensively. When vetoes occur, investor discussions on IIPs often center on governance issues, making these concerns more salient in banks’ risk assessments. Besides, investor inquiries may trigger regulatory investigations, particularly if a veto involves major issues such as M&As. Regulatory concerns or increased compliance risks make lending to such companies less attractive to banks. Empirically, we split the full sample into firms with and without GM-related questions on IIPs and re-estimate the baseline PSM-DID regression for each subgroup. GM Questions is an indicator equal to 1 if firm i receives GM-related investor inquiries or comments on IIPs, and 0 otherwise. The results, reported in column 2 in Table 9, show the coefficient on

## PDF 第 28 页

Table 8. Mechanism analysis

CFRI

Panel A. Corporate information risk after vetoes

```text
(1)                                   (2)
```

AbsDisAcc Dispersion

```text
Veto×Post                              0.044**                               0.007**
                                       (2.573)                               (2.175)
Size                                   −0.043***                             0.004*
                                       (−3.813)                              (1.666)
SOE                                    −0.002                                −0.007
                                       (−0.105)                              (−0.933)
Top1                                   −0.001**                              0.000
                                       (−1.995)                              (0.072)
Growth                                 −0.019*                               −0.011***
                                       (−1.956)                              (−5.326)
Leverage                               0.249***                              −0.001
                                       (4.672)                               (−0.063)
ROA                                    −0.766***                             −0.602***
                                       (−7.543)                              (−24.553)
CashRatio                              −0.133**                              0.008
                                       (−2.561)                              (0.618)
PPE                                    0.024                                 0.015
                                       (0.478)                               (1.261)
Return                                 −0.009                                −0.000
                                       (−1.203)                              (−0.100)
Dividend                               −0.011                                −0.013***
                                       (−1.236)                              (−4.884)
_cons                                  0.952***                              −0.038
                                       (3.878)                               (−0.626)
Firm FE                                Yes                                   Yes
Year FE                                Yes                                   Yes
N                                      3,806                                 4,492
Adjusted-R2                            0.368                                 0.579
```

Panel B. Corporate credit risk after vetoes

```text
(1)                                  (2)
```

Zscore CreditRating

```text
Veto×Post                             −0.216**                             −0.173**
                                      (−2.059)                             (−1.994)
Size                                  −0.857***                            0.633***
                                      (−10.284)                            (4.602)
SOE                                   0.113                                −0.023
                                      (0.586)                              (−0.122)
Top1                                  −0.007                               0.005
                                      (−1.402)                             (0.994)
Growth                                −0.147**                             0.087
                                      (−2.113)                             (1.041)
Leverage                              −8.933***                            −1.600***
                                      (−21.382)                            (−3.181)
ROA                                   2.678***                             0.235
                                      (4.572)                              (0.283)
CashRatio                             1.820***                             0.614
                                      (3.981)                              (1.026)
PPE                                   −0.369                               0.308
                                      (−0.931)                             (0.724)
```

## PDF 第 29 页

Table 8. Continued China Finance

Review Panel B. Corporate credit risk after vetoes International

```text
(1)                                  (2)
```

Zscore CreditRating

```text
Return                                1.115***                             −0.033
                                      (16.913)                             (−0.577)
Dividend                              −0.031                               0.180**
                                      (−0.449)                             (2.135)
_cons                                 27.178***                            4.039
                                      (14.671)                             (1.259)
Firm FE                               Yes                                  Yes
Year FE                               Yes                                  Yes
N                                     5,784                                969
Adjusted-R2                           0.822                                0.847
```

Note(s): Panel A examines how minority shareholder vetoes affect corporate information risk, which is proxied by AbsDisAccit and Dispersion<sub>it</sub>; respectively. AbsDisAccit is the absolute value of discretionary accruals for firm i in year t using the modified Jones (1991) model. Dispersion<sub>it</sub> denotes the analyst forecast dispersion for firm i in year t. VetoPostit is an indicator equal to 1 for the years after the year of firm i’s first veto in year t, and 0 otherwise. The sample is restricted to the three-year window around the first veto (i.e. t−3 to t+3) and is based on the PSM-matched sample. Variable definitions are provided in Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered at the firm level. t-statistics in parentheses<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01 Panel B examines how minority shareholder vetoes affect corporate credit risk, which is proxied by Z-score and CreditRating<sub>it</sub>, respectively. Zscore is Altman’s Z score for firm i in year t, which proxies for corporate bankruptcy risk. CreditRating<sub>it</sub> is the credit rating for firm i in year t, converted into a numeric score that increases with credit quality (lower default risk). VetoPostit is an indicator equal to 1 for the years after the year of firm i’s the first veto, and 0 otherwise. The sample is restricted to the three-year window around the first veto (i.e. t−3 to t+3) and is based on the PSM-matched sample. Variable definitions are provided in the Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered at the firm level. t-statistics in parentheses<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

Veto×Post3GM Questions is significantly negative, indicating that bank loan declines are more significant for firms attracting GM-related investor postings after vetoes.

### 6.6.3 Independent directors’ voting dissent. Independent directors are central to board

monitoring and the protection of minority shareholders. Dissent by independent directors during board deliberations signals governance frictions and potential conflicts of interest between controlling and outside investors, raising concerns about tunneling or other forms of expropriation by controlling shareholders. When such dissent is followed by vetoes at general meetings, the joint evidence provides a stronger indication of internal governance weakness, thereby heightening borrower default risk and leading to tighter bank lending. To test this conjecture, we collect independent directors’ voting records from CSMAR. Since 2004, the CSRC has mandated firms to disclose each director’s voting decisions in board resolution reports, allowing us to systematically track independent directors’ voting records. CSMAR classifies their votes into seven categories: agree, objection, reservation, non-participation, demurral, abstention, and other non-affirmative votes. While only an explicit objection provides a clear signal of dissent, the remaining options also reflect varying degrees of discontent with insiders. Therefore, we classify all six non-agree voting results as dissent and construct IndirDissent, an indicator equal to one if at least one independent director withholds voting support for insider proposals at board meetings, and 0 otherwise. The result, reported in Column 3, Table 9, shows that coefficient on Veto×Post3IndirDissent is significantly negative, indicating that bank loan declines are more significant for firms with independent director dissent.

## PDF 第 30 页

Table 9. Heterogeneity analysis

CFRI

BankLoanRatio

```text
                              (1)            (2)             (3)             (4)
                                   **              ***             ***             **
Veto×Post                     −0.014         −0.015          −0.015          −0.012
                              (−2.002)       (−3.094)        (−2.959)        (−2.524)
Veto×Post3StateBank5          0.010***
```

(2.888)

```text
Veto×Post3GM Questions                       −0.006**
```

(−2.143)

```text
Veto×Post3IndirDissent                                       −0.015***
```

(−3.039)

```text
Veto×Post3Sanction                                                           −0.020**
```

(−2.263)

```text
StateBank5                    −0.012
```

(−1.612)

```text
GM Questions                                 −0.006*
```

(−1.850)

```text
IndirDissent                                                 −0.022*
```

(−1.857)

```text
Sanction                                                                     0.001
```

(0.293)

```text
                                   ***             ***             ***             ***
_cons                         −0.506         −0.520          −0.440          −0.514
                              (−5.418)       (−5.557)        (−5.216)        (−5.506)
Controls                      Yes            Yes             Yes             Yes
Firm FE                       Yes            Yes             Yes             Yes
Year FE                       Yes            Yes             Yes             Yes
N                             5,854          5,854           5,854           5,854
Adjusted-R2                   0.789          0.789           0.789           0.789
```

Note(s): This table reports the heterogeneity effects of vetoes on bank loan financing. VetoPostit is an indicator equal to 1 for the years after the year of firm i’s the first veto, and 0 otherwise. StateBank5is an indicator equal to 1 if at least one of firm i’s lending banks in year t is one of the five largest state-owned banks, and 0 otherwise. GM Questions is an indicator equal to 1 if firm i receives General Meeting (GM)-related investor inquiries on the two official investor interactive platforms (Hu Dong Yi and E Hu Dong), and 0 otherwise. IndirDissent is an indicator equal to 1 if firm i has independent director dissent in year t, and 0 otherwise. Sanction is an indicator equal to one if a regulatory letter was issued for firm i in year t, and 0 otherwise. The sample is restricted to the three-year window around the first veto (i.e. t−3 to t+3) and is based on the matched sample. Variables are defined in Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered by firm. t-statistics in parentheses<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

### 6.6.4 Regulatory sanction letters. Regulatory inquiries function as important deterrents

against corporate misconduct, suggesting unreliable information quality and substantial operational risks to stakeholders, thereby leading banks to higher risk exposure. When firms experiencing vetoes also receive inquiry letters, they can be strong signals that the firm has potentially engaged in misconduct or violated disclosure requirements and heightens banks’ perception of borrower default risk. Banks are likely to interpret regulatory sanctions as additional red flags of agency conflicts, amplifying the adverse impact of vetoes on credit supply. To validate this conjecture, we identify whether a company receives a regulatory letter and construct Sanction as an indicator equal to 1 if a regulatory letter is issued for firm i in year t, and 0 otherwise. We then estimate the effect of vetoes conditional on regulatory oversight. The result, reported in column 4 of Table 9, shows that the coefficient on Veto×Post3Sanction is significantly negative, indicating that bank loan reductions are more pronounced for firms that have received regulatory inquiry letters.

## PDF 第 31 页

### 6.7 Corporate responses to bank loan declines China Finance

In general, debtholders can be categorized as formal creditors (banks) and informal Review debtholders (trade creditors) in the literature. Having shown that vetoes lead to unfavorable International changes in bank loans, we now examine whether firms substitute reduced bank credit with trade credit – a key component of short-term debt. Trade credit represents an important financing alternative because of its accessibility, flexibility, and potential cost advantages relative to traditional bank debt. It is often extended based on established relationships and transaction histories with suppliers, who may provide repayment terms tailored to corporate operational and cash flow conditions. Accordingly, we anticipate target firms will increase their reliance on trade credit financing from suppliers and customers following vetoes. We measure trade credit using three components: TotalTC, defined as the sum of accounts payable, notes payable, and advance receipts scaled by total assets; SupplierTC, defined as the sum of accounts payable and notes payable scaled by total assets; and CustomerTC, defined as advance receipts scaled by total assets. The results, presented in Table 10, suggest that target firms indeed resort to trade credit as a substitute for bank financing following vetoes.

Table 10. Target firm responses to bank loan reductions

```text
                          (1)                     (2)                      (3)
                          TotalTC                 SupplierTC               CustomerTC
Veto×Post                 0.008**                 0.004**                  0.005***
                          (2.123)                 (2.365)                  (2.761)
Size                      0.000                   −0.004**                 −0.004**
                          (0.125)                 (−2.341)                 (−2.148)
SOE                       −0.004                  0.000                    0.002
                          (−0.490)                (0.017)                  (0.459)
Top1                      −0.001***               −0.000                   −0.000
                          (−3.060)                (−0.525)                 (−0.347)
Growth                    0.006*                  0.002*                   0.003**
                          (1.884)                 (1.694)                  (2.016)
                              ***                     ***                      ***
Leverage                  0.184                   0.035                    0.045
                          (13.092)                (6.246)                  (7.179)
ROA                       0.075***                −0.003                   0.003
                          (3.069)                 (−0.321)                 (0.328)
CashRatio                 −0.021                  0.004                    0.005
                          (−1.192)                (0.563)                  (0.577)
PPE                       −0.031*                 −0.006                   −0.022***
                          (−1.800)                (−0.883)                 (−3.050)
Return                    0.005*                  0.001                    0.003**
                          (1.797)                 (1.101)                  (2.355)
Dividend                  0.002                   0.002                    0.002
                          (0.558)                 (1.582)                  (1.595)
_cons                     0.057                   0.079**                  0.095**
                          (0.703)                 (2.189)                  (2.372)
Firm FE                   Yes                     Yes                      Yes
Year FE                   Yes                     Yes                      Yes
N                         5,854                   5,854                    5,854
Adjusted-R2               0.692                   0.542                    0.633
```

Note(s): This table examines whether firms that experience proposal vetoes substitute trade credit for reduced bank lending, using the matched sample. In column (1), TotalTC is the sum of accounts payable, notes payable, and advance receipts scaled by total assets. In column (2), SupplierTC is the sum of accounts payable and notes payable scaled by total assets. In column (3), CustomerTC is advance receipts scaled by total assets. All regressions include firm and year fixed effects. Variables are defined in Appendix 1. All continuous variables are winsorized at the 1st and 99th percentiles. Standard errors are clustered at the firm level. t-statistics in parentheses<sup>*</sup>p < 0.1,<sup>**</sup>p < 0.05,<sup>***</sup>p < 0.01

## PDF 第 32 页

The coefficient on Veto×Post is positive and significant for TotalTC (0.008, t 5 2.123),

CFRI

SupplierTC (0.004, t 5 2.365), and CustomerTC (0.005, t 5 2.761). These findings suggest that firms partially offset reduced bank loans by expanding both supplier-provided and customer-provided trade credit after vetoes.

### 7. Conclusion

Shareholder voting, while widely recognized as a pivotal governance mechanism, has received limited attention regarding its informational value in bank lending decisions. This study bridges this gap by analyzing a novel hand-collected dataset of voting outcomes across shareholder meeting proposals of Chinese A-share listed firms between 2010 and 2023. Our empirical evidence suggests that banks respond negatively to vetoes of proposals initiated by the controlling shareholders and their affiliates. Relative to matched firms, vetoed firms experience a significant decline in bank loans after vetoes, regardless of proposal type. The decline is more salient for short-term loans, accompanied by stricter collateral requirements, reduced access to unsecured credit, and higher borrowing costs.

Our study carries significant practical implications for multiple stakeholders. First, for banks, our findings enhance the identification of governance risks by recognizing vetoes as early warning signals that complement traditional financial metrics, enabling more informed credit decisions and protective covenants. Second, our study suggests that vetoes have real adverse consequences; thus, for corporate boards and management, it is pivotal to improve proposal quality, optimize the decision-making process, and engage more actively with minority shareholders. Last but not least, for regulators, our study offers policy insights into the importance of separate vote counting and disclosure of minority votes, as well as the interaction between capital markets and debt markets. Given that minority dissenting votes can significantly impact a firm’s financing capacity while also drawing attention to governance deficiencies, regulators could mandate more detailed disclosure of voting outcomes on material corporate matters, such as institutional investors’ voting records, and encourage banks to integrate such information into their due diligence and risk monitoring processes to improve bank credit quality.

Authors’ contributions

Chan Ke: Conceptualization, Investigation, Software, Writing-Original draft preparation; Xiaodong Xu: Conceptualization, Methodology, Validation, Supervision, Writing-Review and Editing, and Funding acquisition; Xuezhi Zhang: Conceptualization, Methodology, Supervision, Writing-Review and Editing; Zixun Zhou. Conceptualization, Methodology, Validation, Supervision, and Writing- Reviewing and Editing.

Data availability

All data used are available from the sources indicated in the paper.

### Acknowledgments

All authors have contributed equally to the article. We are responsible for remaining errors.

## PDF 第 33 页

### Appendix 1 China Finance

Review

International

Table A1. Variable definitions

Dependent variables

BankLoanRatio The amount of total bank loans, scaled by total assets LoanRatio The amount of total bank loans, scaled by total liabilities lnBankLoan Natural logarithm of one plus total bank loans ShortLoanRatio The amount of short-term bank loans, scaled by total assets lnShortLoan Natural logarithm of one plus short-term bank loans LongLoanRatio The amount of long-term bank loans, scaled by total assets lnLongLoan Natural logarithm of one plus long-term bank loans

```text
Collateral     Indicator equal to 1 if firm i pledges collateral for bank loans in year t
Credit         Indicator equal to 1 if firm i receives credit (unsecured) loans in year t
```

Interestit The weighted average interest rate, calculated as

P

LoanAmountitj3InterestRateitj j

P

Interestit = where j indexes all newly announced loan facilities of

LoanAmountitj

j

firm i in year t

Explanatory variables

```text
Veto           Indicator equal to 1 if firm i experiences at least one shareholder meeting proposal veto
```

during the sample period, and 0 otherwise

```text
VetoDum        Indicator equal to 1 if firm i’s proposal is vetoed in year t, 0 otherwise
Special        Indicator equal to 1 if firm i experiences at least one veto of a special resolution during the
```

sample period, and 0 otherwise

```text
Routine        Indicator equal to 1 if firm i experiences at least one veto of a routine resolution during the
```

sample period, and 0 otherwise

```text
Veto×Post      Indicator equal to 1 for firm-year observations after firm i’s first veto of shareholder meeting
```

proposals, and 0 otherwise

```text
Special3Post   Indicator equal to 1 for firm-year observations after firm i’s first veto of special proposals,
```

and 0 otherwise

```text
Routine3Post   Indicator equal to 1 for firm-year observations after firm i’s first veto of routine proposals,
```

and 0 otherwise Dissent The average percentage of dissenting votes (including against and abstain) cast by minority

shareholders across all proposals voted on at firm i’s annual and extraordinary general meetings in year t

Mechanism analysis variables

```text
AbsDisAcc      The absolute value of discretionary accruals, estimated using the modified Jones (1991)
```

model, proxied for corporate information risk Dispersion The accuracy of analyst forecast of firm i in year t, calculated by the absolute difference

between the median analyst EPS forecast and realized EPS, scaled by the beginning-of-year stock price, following Brown and Kim (1991) and Lys and Soo (1995)

```text
Zscore         Altman’s (1968) Z-score, which proxies for corporate bankruptcy risk. Higher Z-score
```

values indicate lower default risk CreditRating Corporate credit rating converted into a numeric score that increases with credit quality

(lower default risk) (e.g. AAA+ 5 21, AAA 5 20, etc). Firms with a higher value of CreditRating indicate lower default risk

Heterogeneity analysis variables

```text
StateBank5     Indicator equal to 1 if firm i has at least one of the state-owned Big Five bank as a lender in
```

year t, and 0 otherwise

```text
GM Questions   Indicator equal to 1 if firm i in year t has investor inquiries about general meetings (GMs) on
```

the two official investor interactive platforms

```text
IndirDissent   Indicator equal to 1 if at least one independent director of firm i casts a dissenting vote at a
```

board meeting in year t, and 0 otherwise

```text
Sanction       Indicator equal to 1 if firm i receives a regulatory letter in year t
```

## PDF 第 34 页

Table A1. Continued

CFRI

Other variables

TotalTC The sum of accounts payable, notes payable, and advance receipts, scaled by total assets SupplierTC The sum of accounts payable and notes payable, scaled by total assets CustomerTC The sum of advance receipts, scaled by total assets

Firm-level control variables Size Natural logarithm of total assets for a firm at the end of a year

```text
SOE                 Valued as 1 if it is a state-owned enterprise and 0 otherwise
```

Top1 The ownership of the largest shareholder

```text
Growth              Percent increase in sales from year t−1 to year t
```

Leverage Total liabilities divided by total assets CashRatio Cash and cash equivalents over total assets ROA The ratio of earnings before interests and taxes to average assets PPE The ratio of fixed assets to total assets

```text
Dividend            Indicator equal to 1 if firm i pays a cash dividend in year t, 0 otherwise
```

Return Annual stock return for firm i in year t, assuming cash dividend reinvestments

### Appendix 2

Table A2. Voting matters of routine and special resolutions

```text
Category     Voting threshold       Covered matters
Routine      Simple majority (≥1/2  (i) Board and supervisory board work reports; (ii) profit
proposals    “for” votes)           distribution and loss recovery plans; (iii) appointment, dismissal,
```

and remuneration of directors and supervisors; (iv) annual budget and final accounts; (v) annual report; (vi) other matters not subject to special resolution requirements

```text
Special      Supermajority (≥2/3    (i) Changes in registered capital; (ii) issuance of corporate
proposals    “for” votes)           debentures; (iii) mergers, divisions, dissolution, or liquidation;
```

(iv) amendments to the articles of association; (v) share repurchases; (vi) equity incentive plans and employee stock ownership plans; (vii) other matters with material impact as determined by the general meeting Note(s): The classification of routine versus special resolutions follows the Company Law of the People’s Republic of China, the Guidelines for Articles of Association of Listed Companies and the Rules for the General Meetings of Shareholders of Listed Companies

Notes

### 1. The MoM approval has been adopted in France, Italy, Singapore, Canada, Israel, India, Australia,

Indonesia, and China (including Hong Kong), etc. Refer to OECD (2012). Related Party Transactions and Minority Shareholder Rights. Paris: OECD Publishing. http://dx.doi.org/10.1787/ 9789264168008-en

### 2. In the Chinese context, minority shareholders under the PRC law are generally defined as investors

who hold relatively small ownership stakes and lack definitive control over corporate decision-making. They typically include: (1) shareholders with ownership below 5%, (2) retail investors with minimal shareholdings, (3) institutional investors with relatively small stakes, and (4) shareholders who, despite holding more than 5% of shares, are not aligned with the controlling shareholder’s interests. Drawing on media narratives and prior studies (e.g. Zheng et al., 2016, 2019), we define minority shareholders as all shareholders other than the controlling shareholder (or the largest

## PDF 第 35 页

shareholder) and its affiliated parties. China Finance This definition may lead to some non-controlling blockholders, despite their sizable stakes, being Review classified as minority shareholders. For example, certain shareholders among the top ten largest

International shareholders may fall into this category. However, these blockholders neither possess sole nor joint control over corporate decisions nor have a direct financial interest in the proposals under deliberation. Instead, they engage in governance process primarily by casting votes at general meetings to safeguard their own interests, in a manner similar to traditional minority shareholders. Therefore, we treat them alike as minority shareholders, and regard their dissenting votes that result in vetoes as a form of minority shareholder activism.

### 3. Refer to Mendale Holdings (002397.SZ), “The Reply to the Letter of Concern Issued by the

Shenzhen Stock Exchange (SZSE),” on 27 June 2023, Available at: http://www.cninfo.com.cn/new/ index.jsp

### 4. Source available at: https://www.waizi.org.cn/law/10506.html

### 5. Long-term loans are typically characterized by larger principal amounts, extended maturities, and

elevated inherent risks, making them relatively sticky and less sensitive to the immediate adverse signal conveyed by minority vetoes.

### 6. In China, the authority of general meeting includes a wide range of matters, such as business and

investment strategies; the election and remuneration of directors and supervisors; the ratification of work reports; the approval of annual budgets, financial statements, and charter amendments; the sanctioning of capital adjustments; decisions on profit distribution and loss coverage; the endorsement of bond issuances; and the approval of mergers, splits, dissolution, or liquidation.

### 7. The rules specify which proposal categories are subject to separate counting of minority shareholder

votes, including: (1) the appointment and removal of directors; (2) the formulation or amendment of dividend policies and profit distribution plans; (3) related-party transactions and external guarantees (excluding guarantees provided to controlled subsidiaries), the provision of financial assistance, and changes in the use of proceeds; (4) major asset restructurings, equity incentive plans, and employee stock ownership plans; (5) public equity issuances and applications for cross-market listing transfers; and (6) other matters stipulated by applicable laws, exchange rules, and the firm’s articles of association.

### 8. Source available at: https://www.gov.cn/gongbao/content/2005/content_121466.htm

### 9. According to statistics from China Judgments Online [中国裁判文书网], approximately 23,000

debt-related cases were adjudicated by Chinese courts between 2019 and 2023, making shareholder-creditor debt disputes the second most common type of corporate dispute. Among these, shareholder abuse of limited liability to evade debts accounted for 38.2% of the cases. Source available at: https:// www.sohu.com/a/757729724_121123709

### 10. The website is http://www.cninfo.com.cn

### 11. By systematically identifying proposal sponsors in shareholder meeting resolution documents, we

confirm that all vetoed proposals were initiated by controlling shareholders and their affiliates, and were subsequently rejected by minority shareholders at general meetings.

12. In the matching exercise, we specify a caliper of 0.01–0.05. The results are robust for different chosen

calipers. We report matching results with a caliper of 0.01.

### 13. For example, Zhongyuan Xiehe (600645.SH), a Chinese listed pharmaceutical company, held a total

of 9 GMs in 2018, including one AGM and eight EGMs. The number of shareholders attending each meeting was 18, 159, 257, 34, 43, 18, 20, 82, and 32, respectively. Therefore, the average number of shareholders attending all GMs is (18 + 159+257 + 34 +43 + 18+20 + 82+32)/9 5 73.66. The total number of A-share common shareholders of the company in 2018 was 44,184. Thus, the value of Turnoutit is (73.67/44,184)*100 5 0.1667.

14. For brevity, we do not tabulate these results, but they are available upon request.

### 15. They are the Agricultural Bank of China (ABC), the Bank of China (BOC), the China Construction

Bank (CCB), the Industrial and Commercial Bank of China (ICBC) and the Bank of Communications (BOCOM).

## PDF 第 36 页

### 16. In 2010 and 2013, Chinese regulators established Hu Dong Yi and e Hu Dong, respectively. IIPs

CFRI

empower retail investors to post inquiries and comments online about various aspects of a firm’s operations, finances, and strategic direction. Firms are obliged to designate a representative (typically a board secretary) to respond to these posts.

### References

Aggarwal, R., Dahiya, S. and Prabhala, N.R. (2019), “The power of shareholder votes: evidence from

uncontested director elections”, Journal of Financial Economics, Vol. 133 No. 1, pp. 134-153, doi: 10.1016/j.jfineco.2018.12.002. Agrawal, A.K. (2012), “Corporate governance objectives of labor union shareholders: evidence from

proxy voting”, The Review of Financial Studies, Vol. 25 No. 1, pp. 187-226, doi: 10.1093/rfs/ hhr081.

Ahn, S. and Choi, W. (2009), “The role of bank monitoring in corporate governance: evidence from

borrowers’ earnings management behavior”, Journal of Banking and Finance, Vol. 33 No. 2, pp. 425-434, doi: 10.1016/j.jbankfin.2008.08.013. Allen, F., Carletti, E. and Marquez, R. (2015), “Stakeholder governance, competition, and firm value”,

Review of Finance, Vol. 19 No. 3, pp. 1315-1346. Altman, E.I. (1968), “Financial ratios, discriminant analysis and the prediction of corporate

bankruptcy”, The Journal of Finance, Vol. 23 No. 4, pp. 589-609. Andrei, A.G., Van Oosterhout, J. and Sauerwald, S. (2023), “Symbolic shareholder democracy: toward a

behavioral understanding of the role of shareholder voting in CEO dismissals”, Organization Science. Armstrong, C.S., Gow, I.D. and Larcker, D.F. (2013), “The efficacy of shareholder voting: evidence

from equity compensation plans”, Journal of Accounting Research, Vol. 51 No. 5, pp. 909-950, doi: 10.1111/1475-679x.12023. Becht, M., Polo, A. and Rossi, S. (2016), “Does mandatory shareholder voting prevent bad

acquisitions?”, The Review of Financial Studies, Vol. 29 No. 11, pp. 3035-3067, doi: 10.1093/rfs/ hhw045.

Berger, A.N., Hasan, I. and Zhou, M. (2009), “Bank ownership and efficiency in China: what will

happen in the world’s largest nation?”, Journal of Banking and Finance, Vol. 33 No. 1, pp. 113-130, doi: 10.1016/j.jbankfin.2007.05.016. Bolton, P., Li, T., Ravina, E. and Rosenthal, H. (2020), “Investor ideology”, Journal of Financial

Economics, Vol. 137 No. 2, pp. 320-352, doi: 10.1016/j.jfineco.2020.03.004. Borusyak, K., Jaravel, X. and Spiess, J. (2024), “Revisiting event-study designs: robust and efficient

estimation”, Review of Economic Studies, Vol. 91 No. 6, pp. 3253-3285, doi: 10.1093/restud/ rdae007.

Brav, A., Cain, M. and Zytnick, J. (2022), “Retail shareholder participation in the proxy process:

monitoring, engagement, and voting”, Journal of Financial Economics, Vol. 144 No. 2, pp. 492-522, doi: 10.1016/j.jfineco.2021.07.013. Brochet, F., Ferri, F. and Miller, G.S. (2021), “Investors’ perceptions of activism via voting: evidence

from contentious shareholder meetings”, Contemporary Accounting Research, Vol. 38 No. 4, pp. 2758-2794, doi: 10.1111/1911-3846.12705. Brown, L.D. and Kim, K.J. (1991), “Timely aggregate analyst forecasts as better proxies for market

earnings expectations”, Journal of Accounting Research, Vol. 29 No. 2, pp. 382-385. Brunarski, K.R., Campbell, T.C. and Harman, Y.S. (2015), “Evidence on the outcome of say-on-pay

votes: how managers, directors, and shareholders respond”, Journal of Corporate Finance, Vol. 30, pp. 132-149, doi: 10.1016/j.jcorpfin.2014.12.007. Cai, J., Garner, J.L. and Walkling, R.A. (2009), “Electing directors”, The Journal of Finance, Vol. 64

No. 5, pp. 2389-2421, doi: 10.1111/j.1540-6261.2009.01504.x. Cao, N., McGuinness, P.B. and Xi, C. (2024), “Majority-of-the-minority shareholder votes and

investment efficiency”, Journal of Corporate Finance, Vol. 89, 102656, doi: 10.1016/ j.jcorpfin.2024.102656.

## PDF 第 37 页

Cassell, C.A., Kleppe, T.J. and Shipman, J.E. (2024), “Retail shareholders and the efficacy of proxy China Finance

voting: evidence from auditor ratification”, Review of Accounting Studies, Vol. 29 No. 1, Review pp. 75-108, doi: 10.1007/s11142-022-09719-8.

International Cengiz, D., Dube, A., Lindner, A. and Zipperer, B. (2019), “The effect of minimum wages on low-

wage jobs”, The Quarterly Journal of Economics, Vol. 134 No. 3, pp. 1405-1454, doi: 10.1093/ qje/qjz014.

Chen, H., Chen, J.Z., Lobo, G.J. and Wang, Y. (2010), “Association between borrower and lender state

ownership and accounting conservatism”, Journal of Accounting Research, Vol. 48 No. 5, pp. 973-1014, doi: 10.1111/j.1475-679x.2010.00385.x. Chen, Z., Ke, B. and Yang, Z. (2013), “Minority shareholders’ control rights and the quality of

corporate decisions in weak investor protection countries: a natural experiment from China”, The Accounting Review, Vol. 88 No. 4, pp. 1211-1238, doi: 10.2308/accr-50424. Chen, P.F., He, S., Ma, Z. and Stice, D. (2016), “The information role of audit opinions in debt

contracting”, Journal of Accounting and Economics, Vol. 61 No. 1, pp. 121-144, doi: 10.1016/ j.jacceco.2015.04.002.

Chen, J., Jain, B.A. and Huang, J. (2023), “Proxy contests and debt contracting behavior: the interplay

of managerial, shareholder and creditor incentives”, Journal of Business Finance and Accounting, Vol. 50 Nos 9-10, pp. 1867-1909, doi: 10.1111/jbfa.12676. Chen, Y., Ofosu, E. and Pittman, J. (2026), “The cost of investor protection: bank loan contracting

during SEC investigations”, The Accounting Review, Vol. 101 No. 1, pp. 203-234, doi: 10.2308/ tar-2024-0405.

Cheng, X., Sharma, D.S., Smith, D.B. and Tanyi, P.N. (2025), “Valuation of shareholder dissenting

votes when management is entrenched”, Journal of Accounting and Public Policy, Vol. 54, 107370, doi: 10.1016/j.jaccpubpol.2025.107370. Claessens, S., Djankov, S. and Lang, L.H. (2000), “The separation of ownership and control in East

Asian corporations”, Journal of Financial Economics, Vol. 58 Nos 1-2, pp. 81-112, doi: 10.1016/ s0304-405x(00)00067-2. Costello, A.M. and Wittenberg-Moerman, R. (2011), “The impact of financial reporting quality on debt

contracting: evidence from internal control weakness reports”, Journal of Accounting Research, Vol. 49 No. 1, pp. 97-136, doi: 10.1111/j.1475-679x.2010.00388.x. Cu~nat, V., Gine, M. and Guadalupe, M. (2012), “The vote is cast: the effect of corporate governance on

shareholder value”, The Journal of Finance, Vol. 67 No. 5, pp. 1943-1977, doi: 10.1111/j.1540- 6261.2012.01776.x.

Deng, S., Willis, R.H. and Xu, L. (2014), “Shareholder litigation, reputational loss, and bank loan

contracting”, Journal of Financial and Quantitative Analysis, Vol. 49 No. 4, pp. 1101-1132, doi: 10.1017/s002210901400057x. Denis, D.K. and McConnell, J.J. (2003), “International corporate governance”, Journal of Financial

and Quantitative Analysis, Vol. 38 No. 1, pp. 1-36. Dent, G.W. Jr (2010), “The essential unity of shareholders and the myth of investor short-termism”,

Delaware Journal of Corporate Law, Vol. 35 No. 1, pp. 97-128. DesJardine, M.R., Zhang, M. and Shi, W. (2023), “How shareholders impact stakeholder interests: a

review and map for future research”, Journal of Management, Vol. 49 No. 1, pp. 400-429, doi: 10.1177/01492063221126707. Dressler, E. and Mugerman, Y. (2022), “Doing the right thing? The voting power effect and

institutional shareholder voting”, Journal of Business Ethics, Vol. 183 No. 4, pp. 1-24, doi: 10.1007/s10551-022-05108-y. Duan, Y., Jiao, Y. and Tam, K. (2021), “Conflict of interest and proxy voting by institutional investors”,

Journal of Corporate Finance, Vol. 70, 102089, doi: 10.1016/j.jcorpfin.2021.102089. Duong, H.N., Khalifa, M., Sheikhbahaei, A. and Sualihu, M.A. (2024), “Corporate noncompliance: do

corporate violations affect bank loan contracting?”, Journal of Banking and Finance, Vol. 166, 107225, doi: 10.1016/j.jbankfin.2024.107225.

## PDF 第 38 页

Ertimur, Y., Ferri, F. and Oesch, D. (2018), “Understanding uncontested director elections”,

CFRI

Management Science, Vol. 64 No. 7, pp. 3400-3420, doi: 10.1287/mnsc.2017.2760. Ezzamel, M., Xiao, J.Z. and Yuan, R. (2020), “Can small shareholders protect their interests from

expropriation: the case of a Chinese bank”, Management and Organization Review, Vol. 16 No. 1, pp. 139-168, doi: 10.1017/mor.2019.23. Faccio, M. and Lang, L.H. (2002), “The ultimate ownership of Western European corporations”,

Journal of Financial Economics, Vol. 65 No. 3, pp. 365-395, doi: 10.1016/s0304-405x(02) 00146-0.

Fan, J.P., Titman, S. and Twite, G. (2012), “An international comparison of capital structure and debt

maturity choices”, Journal of Financial and Quantitative Analysis, Vol. 47 No. 1, pp. 23-56, doi: 10.1017/s0022109011000597. Firth, M., Lin, C., Liu, P. and Wong, S.M. (2009), “Inside the black box: bank credit allocation in

China’s private sector”, Journal of Banking and Finance, Vol. 33 No. 6, pp. 1144-1155, doi: 10.1016/j.jbankfin.2008.12.008. Fischer, P.E., Gramlich, J.D., Miller, B.P. and White, H.D. (2009), “Investor perceptions of board

performance: evidence from uncontested director elections”, Journal of Accounting and Economics, Vol. 48 Nos 2-3, pp. 172-189, doi: 10.1016/j.jacceco.2009.09.002. Fried, J.M., Kamar, E. and Yafeh, Y. (2020), “The effect of minority veto rights on controller pay

tunneling”, Journal of Financial Economics, Vol. 138 No. 3, pp. 777-788, doi: 10.1016/ j.jfineco.2020.06.015.

Goranova, M. and Ryan, L.V. (2014), “Shareholder activism: a multidisciplinary review”, Journal of

Management, Vol. 40 No. 5, pp. 1230-1268. Graham, J.R., Li, S. and Qiu, J. (2008), “Corporate misreporting and bank loan contracting”, Journal of

Financial Economics, Vol. 89 No. 1, pp. 44-61, doi: 10.1016/j.jfineco.2007.08.005. Gray, P., Koh, P.S. and Tong, Y.H. (2009), “Accruals quality, information risk and cost of capital:

evidence from Australia”, Journal of Business Finance and Accounting, Vol. 36 Nos 1-2, pp. 51-72, doi: 10.1111/j.1468-5957.2008.02118.x. Guo, K., Ke, B. and Tang, S. (2023), “Private firms’ financial constraints and share pledging by

controlling shareholders of publicly listed firms: evidence from China”, Journal of Corporate Finance, Vol. 80, 102393, doi: 10.1016/j.jcorpfin.2023.102393. Hart, O. (1996), “Theories of optimal capital structure: a managerial discretion perspective”, in

Economics in a Changing World: Volume 2 Microeconomics, Palgrave Macmillan UK, London, pp. 204-235.

Hillman, A.J., Shropshire, C., Certo, S.T., Dalton, D.R. and Dalton, C.M. (2011), “What I like about

you: a multilevel study of shareholder discontent with director monitoring”, Organization Science, Vol. 22 No. 3, pp. 675-687. Houston, J. and James, C. (1996), “Bank information monopolies and the mix of private and public

debt claims”, The Journal of Finance, Vol. 51 No. 5, pp. 1863-1889, doi: 10.1111/j.1540- 6261.1996.tb05229.x.

Huang, L., Ying, Q. and Han, M. (2025), “Can minority shareholders’ online voice restrain controlling

shareholders’ tunneling?”, Corporate Governance: An International Review, Vol. 33 No. 4, pp. 850-872, doi: 10.1111/corg.12628. Iliev, P., Lins, K.V., Miller, D.P. and Roth, L. (2015), “Shareholder voting and corporate governance

around the world”, The Review of Financial Studies, Vol. 28 No. 8, pp. 2167-2202, doi: 10.1093/ rfs/hhv008.

Jensen, M.C. (1986), “Agency costs of free cash flow, corporate finance, and takeovers”, The American

Economic Review, Vol. 76 No. 2, pp. 323-329. Jones, J.J. (1991), “Earnings management during import relief investigations”, Journal of Accounting

Research, Vol. 29 No. 2, pp. 193-228. Ke, C., Zhang, X. and Zhou, Z. (2024), “From apathy to activism: shareholder dissent on director’s pay

proposals and board effectiveness”, The British Accounting Review, Vol. 56 No. 6, 101360.

## PDF 第 39 页

Kim, J.B., Song, B.Y. and Zhang, L. (2011), “Internal control weakness and bank loan contracting: China Finance

evidence from SOX Section 404 disclosures”, The Accounting Review, Vol. 86 No. 4, Review pp. 1157-1188, doi: 10.2308/accr-10036.

International Kimbro, M.B. and Xu, D. (2016), “Shareholders have a say in executive compensation: evidence from

say-on-pay in the United States”, Journal of Accounting and Public Policy, Vol. 35 No. 1, pp. 19-42, doi: 10.1016/j.jaccpubpol.2015.08.003. La Porta, R., Lopez-de-Silanes, F., Shleifer, A. and Vishny, R.W. (1997), “Legal determinants of

external finance”, The Journal of Finance, Vol. 52 No. 3, pp. 1131-1150, doi: 10.2307/ 2329518.

La Porta, R., Lopez-de-Silanes, F., Shleifer, A. and Vishny, R.W. (1999), “Corporate ownership

around the world”, The Journal of Finance, Vol. 54 No. 2, pp. 471-517, doi: 10.1111/0022- 1082.00115.

Li, N. (2021), “Do majority-of-minority shareholder voting rights reduce expropriation? Evidence from

related party transactions”, Journal of Accounting Research, Vol. 59 No. 4, pp. 1385-1423, doi: 10.1111/1475-679x.12357. Li, H., Wang, Z. and Liu, J. (2024), “Short-term credit and bidirectional rent-seeking between banks

and firms: evidence and formation mechanisms”, Economic Research Journal, Vol. 59 No. 9, pp. 23-41, (in Chinese). Lin, J., Li, F., Zheng, S.X. and Zhou, M. (2023), “Minority shareholder voting and dividend

policy”, Journal of Banking and Finance, Vol. 148, 106748, doi: 10.1016/ j.jbankfin.2022.106748. Liu, Y. and Wu, X. (2023), “How does shareholder governance affect the cost of borrowing? Evidence

from the passage of anti-takeover provisions”, Journal of Accounting and Economics, Vol. 75 Nos 2-3, 101569, doi: 10.1016/j.jacceco.2022.101569. Liu, C., Zeng, Q. and Liu, L. (2023), “Strict financial regulation, longer-term deposits and loans, and

funding long-term projects with short-term debts”, Economic Research Journal, Vol. 58 No. 10, pp. 75-92, (in Chinese). Lys, T. and Soo, L.G. (1995), “Analysts’ forecast precision as a response to competition”, Journal of

Accounting, Auditing & Finance, Vol. 10 No. 4, pp. 751-765. Purohit, S. and Desai, N. (2025), “Voting on auditor ratification by shareholder type: impact of

institutional shareholder dissent on NAS fees and audit quality”, Journal of Accounting, Auditing and Finance, Vol. 40 No. 1, pp. 49-75, doi: 10.1177/0148558x221142798. Qian, J. and Strahan, P.E. (2007), “How laws and institutions shape financial contracts: the case of bank

loans”, The Journal of Finance, Vol. 62 No. 6, pp. 2803-2834, doi: 10.1111/j.1540- 6261.2007.01293.x.

Sauerwald, S., Van Oosterhout, J. and Van Essen, M. (2016), “Expressive shareholder democracy: a

multilevel study of shareholder dissent in 15 Western European countries”, Journal of Management Studies, Vol. 53 No. 4, pp. 520-551, doi: 10.1111/joms.12171. Shleifer, A. and Vishny, R.W. (1997), “A survey of corporate governance”, The Journal of Finance,

Vol. 52 No. 2, pp. 737-783, doi: 10.1111/j.1540-6261.1997.tb04820.x. Tingle, B. (2021), “Expressive voting and irrational outcomes in corporate elections”, McGill Law

Journal, Vol. 67 No. 1, pp. 1-49, doi: 10.7202/1092014ar. Wing, C., Freedman, S.M. and Hollingsworth, A. (2024), Stacked Difference-In-Differences (No.

w32054), NBER Working Paper 32054, doi: 10.3386/w32054. Yermack, D. (2010), “Shareholder voting and corporate governance”, Annual Review of

Financial Economics, Vol. 2 No. 1, pp. 103-125, doi: 10.1146/annurev-financial-073009- 104034.

Zheng, G., Cai, G. and Lu, X. (2016), “An analytical framework of minority shareholders

governance: the case study on Konka group”, Management World, No. 12, pp. 145-158, 188, (in Chinese).

## PDF 第 40 页

Zheng, Z., Shi, L., Huang, J. and Guo, J. (2019), “Influential factors and economic consequences of

CFRI

minority shareholders’ decisions: evidence from listed companies in China”, The Journal of World Economy, Vol. 42 No. 1, pp. 170-192, (in Chinese). Zytnick, J. and Jackson, R.J. Jr (2024), Individual Investor Ideology, SSRN 5054952.

Corresponding author

Xiaodong Xu can be contacted at: xuxd@sjtu.edu.cn

For instructions on how to order reprints of this article, please visit our website: www.emeraldgrouppublishing.com/licensing/reprints.htm Or contact us for further details: permissions@emeraldinsight.com
