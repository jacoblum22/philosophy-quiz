# Philosophy Quiz Questions

This directory contains all questions organized by axiom. Each axiom has its own JSON file.

## Structure

Each question has the following fields:

```json
{
  "id": "normative_001",           // Unique identifier: axiom_number
  "axiom": "normative_ethics",     // Which axiom this primarily measures
  "type": "scenario|direct|forced_choice|rating",  // Question format
  "text": "The question text...",  // The actual question
  "options": [                     // Answer choices
    {
      "text": "Answer text",
      "effects": {                 // How this answer affects scores
        "consequentialism": 2,     // Positive = more aligned
        "deontology": -1           // Negative = less aligned
      }
    }
  ],
  "tags": ["trolley", "classic"],  // For searching/filtering
  "source": "Foot 1967",           // Academic source if applicable
  "notes": "Design notes..."       // Why this question was included
}
```

## Axiom Files

1. `axiom1_normative_ethics.json` - Consequentialism vs Deontology vs Virtue vs Care
2. `axiom2_metaethics.json` - Moral Realism spectrum
3. `axiom3_constraints.json` - Absolutism vs Context-dependence
4. `axiom4_authority.json` - Source of moral authority
5. `axiom5_scope.json` - Who deserves moral consideration
6. `axiom6_individual_collective.json` - Rights vs Community
7. `axiom7_value_structure.json` - Monism vs Pluralism
8. `axiom8_human_problem.json` - What's wrong with humans
9. `axiom9_epistemology.json` - How we know moral truths
10. `axiom10_free_will.json` - Moral responsibility

## Scoring System

- Each answer affects one or more positions within the axiom
- Scores range from -2 (strongly against) to +2 (strongly aligned)
- Final position is determined by highest score within each axiom
- Cross-loading questions may affect multiple axioms
