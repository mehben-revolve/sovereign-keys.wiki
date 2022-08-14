<div id="top"></div>
<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion
*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->

<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![GNU GPLv3 License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]


<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/d2si/sovereign-keys">
    <img src="images/logo.jpg" alt="Logo" width="256" height="128">
  </a>

<h3 align="center">Sovereign Keys</h3>

  <p align="center">
    An encryption system for AWS EC2 instances using external, customer owned HSMs as a backend
    <br />
    <a href="https://github.com/d2si/sovereign-keys"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/d2si/sovereign-keys">View Demo</a>
    ·
    <a href="https://github.com/d2si/sovereign-keys/issues">Report Bug</a>
    ·
    <a href="https://github.com/d2si/sovereign-keys/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#supported-cloud-provider-and-service">Supported Cloud provider and service</a></li>
        <li><a href="#supported-operating-systems-and-platform">Supported Operating Systems and platform</a></li>
        <li><a href="#supported-hsms">Supported HSMs</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#aws-costs">AWS Costs</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#usage">Usage</a></li>
        <li><a href="#destroy-and-recreate-resources">Destroy and recreate resources</a></li>
      </ul>
    </li>
    <li>
      <a href="#architecture">Architecture</a>
      <ul>
        <li><a href="#technical-overview">Technical Overview</a></li>
        <li><a href="#functional-design">Functional Design</a></li>
        <li><a href="#cryptographic-security">Cryptographic security</a></li>
        <li><a href="#key-hierarchy">Key hierarchy</a></li>
        <li><a href="#customer-instance-interactions-with-sovereign-keys">Customer instance interactions with Sovereign Keys</a></li>
      </ul>
    </li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
# About The Project

Sovereignty has become a major concern for companies with the rise of Cloud computing. It has mainly revolved around the protection of data from the Cloud provider itself. `Sovereign Keys` aims to address this question.

First a word of clarification: **NO TECHNICAL SOLUTION** CAN PROVIDE YOU WITH THE **ABSOLUTE CERTAINTY** THAT YOUR CLOUD PROVIDER CANNOT ACCESS THE DATA YOU PROCESS IN THE CLOUD AND `SOVEREIGN KEYS` **DOES NOT** MAKE SUCH A CLAIM.

That being said, `Sovereign Keys` **does** bring you complementary assurances. Generally, `Sovereign Keys` is designed around the hypothesis that your Cloud provider (i.e. AWS) **is not** actively seeking to steal your data for its own gain, but rather that it can be forced by the law to surrender your data to a (foreign) government. It means that, while `Sovereign Keys` gives you additional data protection guarantees against AWS itself, it is also an excuse that AWS can use to argue they cannot comply with legally issued requests to access your data (e.g. requests issued under the CLOUD Act).

Diving deep into the additional data protection guarantees against AWS itself and the hypothesis we make is not the purpose of this document, nevertheless we can highlight some key points.

The core assumption we make is that AWS **cannot** read the memory (RAM) of a live EC2 instance. Without such an assumption, there is simply nothing we can possibly do at the present time to protect our data. If you believe that this assumption is wrong and you want to protect your data, you should simply not process your data in any Cloud. That being said, this assumption is a realistic one: AWS uses its own Hypervisor technology called [Nitro](https://aws.amazon.com/ec2/nitro/) which does not provide the technical ability to read the instances' live memory. This is also verified by a third party.

Given the previous assumption, we can consider two general threat models:
1. AWS can **READ** EBS volumes and network packets. In that case, `Sovereign Keys` will protect your data.
2. AWS can **READ and WRITE** EBS volumes and network packets. In that case, `Sovereign Keys` will not be able to completely negate all the various ways AWS could use to fool the system and retrieve your data **BUT** it should be possible to detect by correlating `Sovereign Keys` logs with your own logs.

<p align="right">(<a href="#top">back to top</a>)</p>

## Supported Cloud provider and service
`Sovereign Keys` only supports Amazon Web Services (AWS) and only such services that allow you to access the Operating System as an administrator.

Such supported services includes:
- EC2 instances
- ECS/EKS worker instances
- Elastic Beanstalk instances
- Lightsail instances

As it does not provide access to the Operating System, Amazon Relational Database Service (RDS) **is NOT supported**.

<p align="right">(<a href="#top">back to top</a>)</p>

## Supported Operating Systems and platform
Currently, the `Sovereign Keys` agent supports the following Operating System:
- Any Linux distribution as long as LUKS, curl and openssl are available
- Any Windows server after 2012 R2 included (the Agent creation is in the backlog, <a href="https://github.com/d2si/sovereign-keys/issues">Request Feature</a> if you wish to tell us to accelerate on that)

x86, x86_64 and ARM are all supported, depending on the OS support (the agent is really just a bunch of scripts, nothing is compiled).

<p align="right">(<a href="#top">back to top</a>)</p>

## Supported HSMs
Currently, `Sovereign Keys` supports the following Hardware Security Module (HSM) products:
- [AWS CloudHSM (v2)](https://aws.amazon.com/cloudhsm/)
- [Atos (Bull) Trustway Proteccio netHSM](https://atos.net/en/solutions/cyber-security/data-protection-and-governance/hardware-security-module-trustway-proteccio-nethsm)

Additional HSMs can be supported but will require additional code. `Sovereign Keys` use the widely implemented [PKCS#11](https://en.wikipedia.org/wiki/PKCS_11) standard to communicate with the HSMs, but unfortunately each vendor has some specifics in its implementation, so it is not possible to simply "plug" any HSM.

<p align="right">(<a href="#top">back to top</a>)</p>