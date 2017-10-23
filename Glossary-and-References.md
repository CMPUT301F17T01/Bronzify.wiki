# Glossary

**Habit Type**
- Habit types have habit events that occur on set times

**Habit Event**
- Individual, dated instances of a habit type

**Priority Habits**
- Habits with events arriving in the current day

**Activity**
- Android Activity screen, describes a new 'page' within the app

**Unit Test**
- Simple functionality test that will be run often on the development machine; should be fast and simple

**Instrumented Test**
- More specific use case or scenario test that runs on the android machine; can be more complicated

**Fragment**
- A fragment is a class that represents a behaviour or portion of the User Interface within an Activity

# Conventions

**Camel Case**
- Attributes
- Methods
- Classes (with first letter capitalised)
- Resources (images etc.)
- App manifest

**Underscore**
- Constants (all caps)
- Layout files

**Dashed Lowercase**
- Branch names

**Branch Conventions**
- Master is the parent branch
- Development is the main branch for applying work to
- Master may only be changed via merges with development
- Work is not done on development, but instead merged with working branches
- Branches off of development are working branches, named after their purpose
* Summary: There are three main streams: master, development, and working branches. Development changes according to working branches that merge with it, and master may only change on major versions when development is considered to be fully functional. Hotfixes may be applied directly to development. Nothing may be applied directly to master.

# References

## 3rd Party Code

* JEST is used to integrate our application with ElasticSearch.

***

### [JEST](https://github.com/searchbox-io/Jest/tree/es_1.0)
Copyright 2013 www.searchly.com

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this work except in compliance with the License. You may obtain a copy of the License in the LICENSE file, or at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.