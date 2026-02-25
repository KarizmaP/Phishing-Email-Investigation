# Phishing-Email-Investigation

## Objective

Analyze a suspicious email to determine whether it is a phishing attempt (in TryHackMe's SOC Level 1 Learning Path)

## Scenario

A user reported receiving an urgent email requesting password verification through an external link.

## Tools Used

- TryHackMe SOC Level 1 lab material
- Email header analyzer
- Manual inspection techniques

## Investigation Process

1. Examined sender email address.
2. Reviewed email headers.
3. Inspected embedded link.
4. Analyzed message content.

## Indicators of Compromise (IOCs)

- Suspicious domain name
- External redirect URL
- Failed email authentication checks
- Social engineering tactics

## Conclusion

The email displayed multiple phishing indicators, including a spoofed domain, authentication failures, and urgency-based social engineering. Users should be educated on verifying sender domains and avoiding suspicious links.
