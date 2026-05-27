# Revit AI BIM Agent: Generative Open-Source Framework

## Overview
The Revit AI BIM Agent is an open-source, multi-agent AI framework integrated directly into Autodesk Revit. Developed by a team of structural and architectural engineers, this project introduces an autonomous, prompt-based generative engine that takes control of building modeling, multi-disciplinary coordination, and compliance checking. 

The system processes initial prompts, basic conceptual sketches, and complex datasets to advance large-scale building projects phase-by-phase across four primary engineering disciplines: Architecture, Structure, MEP (Mechanical, Electrical, Plumbing), and Construction Management. By automating repetitive tasks and ensuring real-time coordination, the framework aims to compress traditional design timelines from several months into just a few days, providing high-precision, enterprise-level BIM capabilities to individual users.

## Core Features
* Autonomous Revit Control: Functions as an intelligent agent that directly interfaces with the Revit canvas to generate and modify parametric building elements based on natural language inputs.
* Engineering Standards and Neufert Compliance: Design boundaries and decision-making logic are strictly governed by Neufert Architects' Data and international BIM execution protocols, ensuring all generated spatial layouts meet professional engineering criteria.
* Interdisciplinary Coordination and Clash Detection: Eliminates coordination errors between architectural, structural, and mechanical teams by executing automated clash detection and structural compliance checks in real time during the generative process.
* Automated Quantification and Scheduling: Automatically extracts accurate material takeoffs, project phasing timelines, and site status documentation directly from the generated geometric models.

## System Architecture
The framework utilizes a three-tier pipeline to connect advanced large language models with the BIM environment:
1. Input Layer: Ingests architectural requirements, functional programming parameters, and basic spatial constraints provided by the user.
2. Processing Core: The AI agent parses the design intent, cross-references it with embedded engineering rulesets (such as Neufert data), and defines the exact topological and parametric operations required.
3. Execution Layer: Executes native commands within the Autodesk Revit environment using Python and C# via the Revit API, dynamically modifying the project database.

## Development Roadmap
* Phase 1: Establish the conceptual multi-agent coordination architecture and prompt parsing schemas.
* Phase 2: Develop core Python scripts for automated parameter population and element drawing via the Revit API.
* Phase 3: Integrate real-time Neufert rule-checking and automated geometric compliance engines.
* Phase 4: Scale the framework to process and generate highly detailed Level of Development (LOD) 350+ models.

## About the Project Team
This open-source framework is led by Vahid Rahimi, an engineering consultant and BIM instructor with over ten years of professional experience in structural design, architectural workflows, and educational space planning, working alongside a dedicated team of construction software and structural engineers. The team's mission is to democratize advanced BIM automation and make multi-agent design tools accessible to the global engineering community.

## Contributing
Contributions from BIM managers, software developers, Revit API experts, and AI researchers are highly encouraged. Details regarding code submissions, architectural schemas, and development guidelines will be published in the upcoming contribution documentation.

---
*Technical Note: Due to the high token density of IFC datasets, multi-disciplinary rulesets, and extensive Revit API codebases, this framework requires models with massive context windows and advanced reasoning capabilities, such as Claude Max, to operate effectively without data fragmentation.*
