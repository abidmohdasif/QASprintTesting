# QA Summary Report

**Game Tested:** Fishing Game  
**Dev Team:** Marcus Ceradini, Even Yango, Bianca, Ayah Abdalla/repo]  
**QA Team:** Abid Asif, Masoud Moawiye, Karim, Simone
**Testing Period:** Week 6 (Tue–Fri)  
**Report Date:** 02/13/2026

---

## Executive Summary

We conducted comprehensive QA testing on **Fishing Game** over 4 days. Our team tested core features, ran test scenarios, and filed three GitHub Issues documenting bugs across all severity levels.

**Key Finding:** The the core game works, but many features do not work.

---

## Testing Overview

### What We Tested

- Happy path (normal gameplay) ✓  
- Edge cases ✓  
- Win/lose conditions ✓  
- State management ✓ 

---

## Coverage Summary

### Features Tested

- Catching fish feature: 80% tested  
- Rounds feature: 80% tested  
- Getting eaten feature: 70% tested

### Test Types

- Functional testing 
- Negative testing 
- Boundary testing   
- Exploratory testing  

---

## Bug Summary

### By Severity

- **Critical:** 0 bugs (game-breaking)  
- **High:** 1 bugs (core features broken)  
- **Medium:** 2 bugs (partial functionality issues)  
- **Low:** 3 bugs (cosmetic or minor edge cases)  

**Total Bugs Filed:** [3]

---

### By Category

- Input Validation: [1] bugs  
- Logic Errors: [1] bugs  
- State Management: [1] bugs  
- UI/UX Issues: [0] bugs  
- Other: [0] bugs  

---

## High-Priority Issues (Fix ASAP)

These bugs affect core features but don't prevent gameplay.

| # | Title    | Severity | GitHub Issue |
|---|----------|----------|--------------|
| 1 | Shark doesn't eat you after not eating "enough" fish   | High     | https://github.com/abidmohdasif/QASprintTesting/issues/6|
---

## Medium & Low Priority Issues

Documented in GitHub Issues. These can be deferred or fixed in sequence.

---

## Testing Insights

### What Worked Well

- Overall game works well
- Code quality made testing easier 
- Clear documentation helped understanding

### Areas for Improvement

- Need to have an ending to the game  

### Critical Fixes (Priority 1)
  
- Fix the getting eaten from shark feature. It prevents you from losing the game.

---

## Test Environment

- **Platform:** Python terminal 
- **Game Version:** 02/13/2026
- **Testing Tools:** Manual testing + GitHub Issues  

---

## All GitHub Issues

Complete list of filed bugs: See dev team repo for all open GitHub Issues tagged **qa-week6**
https://github.com/abidmohdasif/QASprintTesting/issues

---

## Conclusion

[Summary of testing effort and findings. One paragraph.]

The game has **3 documented issues** ranging from critical to cosmetic. With focused effort on critical bugs, the core gameplay loop is playable. Input validation and state management are the areas needing most attention.

---

## QA Team Sign-Off

**Test Lead:** Karim  
**Submitted:** 02/13/2026

### Team Members

- Masoud  
- Simone
- Karim 
- Abid  

---


**End of Report**
