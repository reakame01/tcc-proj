<template>
  <div class="pa-4">
    <v-container>
      <!-- Header Section -->
      <v-row class="mb-6">
        <v-col cols="12" class="text-center">
          <v-avatar size="120" class="mb-4">
            <v-img src="/images/rbpicture.png" alt="Profile"></v-img>
          </v-avatar>
          <h1 class="text-h3 font-weight-bold mb-2">Ratthasart Boonchit</h1>
          <p class="text-h6 text-grey-darken-1 mb-4">Full Stack Developer/Senior Developer/System Analyst</p>
          <v-chip color="primary" class="mr-2">Available for work</v-chip>
          <v-chip color="success">7+ Years Experience</v-chip>
        </v-col>
      </v-row>

      <!-- Summary Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-account-outline</v-icon>
          Summary
        </v-card-title>
        <v-card-text>
          <p class="text-body-1">
            Passionate Full Stack Developer with 7+ years of experience in building scalable web applications. 
            Expertise in Vue.js, Node.js, and modern web technologies. Strong problem-solving skills and 
            commitment to writing clean, maintainable code. Seeking opportunities to contribute to innovative 
            projects and grow professionally.
          </p>
        </v-card-text>
      </v-card>

      <!-- Detail Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-information-outline</v-icon>
          Detail
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="6">
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">Full Name</v-list-item-title>
                  <v-list-item-subtitle>Ratthasart Boonchit</v-list-item-subtitle>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">Email</v-list-item-title>
                  <v-list-item-subtitle>ratthasart.boonchit@gmail.com</v-list-item-subtitle>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">Phone</v-list-item-title>
                  <v-list-item-subtitle>(+66) 099-1649330</v-list-item-subtitle>
                </v-list-item>
              </v-list>
            </v-col>
            <v-col cols="12" md="6">
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">Location</v-list-item-title>
                  <v-list-item-subtitle>Bangkok, Thailand</v-list-item-subtitle>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">LinkedIn</v-list-item-title>
                  <v-list-item-subtitle>linkedin.com/in/ratthasart-boonchit</v-list-item-subtitle>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="text-caption text-grey">GitHub</v-list-item-title>
                  <v-list-item-subtitle>github.com/reakame01</v-list-item-subtitle>
                </v-list-item>
              </v-list>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>

      <!-- Experience Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-briefcase-outline</v-icon>
          Experience
        </v-card-title>
        <v-card-text>
          <v-timeline density="compact">
            <v-timeline-item>
              <template v-slot:icon>
                <v-icon color="primary">mdi-office-building</v-icon>
              </template>
              <div class="mb-4">
                <h3 class="text-h6 font-weight-bold">Senior Engineer</h3>
                <p class="text-subtitle-1 text-primary">NXP Manufacturing (Thailand) Ltd., Bangkok</p>
                <p class="text-caption text-grey">Apr 2022 — Dec 2025</p>
                <ul class="mt-2">
                  <li>• Developed a cross-platform (Web & Mobile) application for real-time accident report to empower employees to submit hazards instantly to the EHS team.</li>
                  <li>• Engineered a data dashboard to analyze risk trends, reducing reporting-to-resolution time by 50% and saving the EHS team 10+ hours per week.</li>
                  <li>• Optimized workflows by debug and maintain critical support applications, enhancing daily operation work efficiency and reducing downtime.</li>
                  <li>• Refactored legacy web applications to optimize data processing, reducing decision-making errors and manual work time for engineers.</li>
                  <li>• Modernized the inventory tracking system by integrated with SAP, Improve the material withdrawal process and improving data accuracy.</li>
                  <li>• Mentored junior developers in a practical way and accelerated their improving overall team productivity.</li>
                </ul>
              </div>
            </v-timeline-item>
            <v-timeline-item>
              <template v-slot:icon>
                <v-icon color="primary">mdi-office-building</v-icon>
              </template>
              <div class="mb-4">
                <h3 class="text-h6 font-weight-bold">Application Support (On-site at NXP)</h3>
                <p class="text-subtitle-1 text-primary">Professional One Co.,Ltd</p>
                <p class="text-caption text-grey">Jun 2019 — Apr 2022</p>
                <ul class="mt-2">
                  <li>• Automated asset management workflows, including tracking withdrawal approvals. Reduced manual paperwork and accelerated the approval cycle for Finance and Engineer teams.</li>
                  <li>• Managed and maintained an aria accessibility management application; performed bug fixes and led the server migration and redeployment process to ensure 100% system availability.</li>
                  <li>• Designed workflows for web applications, managing multi-stage email notifications and approval hierarchies to ensure a seamless request lifecycle.</li>
                  <li>• Redesigned the UI/UX of a legacy web application with a focus on user-centric design, enhancing operational comfort and reducing the time required for users to complete daily tasks.</li>
                </ul>
              </div>
            </v-timeline-item>
            <v-timeline-item>
              <template v-slot:icon>
                <v-icon color="primary">mdi-office-building</v-icon>
              </template>
              <div>
                <h3 class="text-h6 font-weight-bold">Junior Programmer</h3>
                <p class="text-subtitle-1 text-primary">Home Product Center Public Co,.Ltd,</p>
                <p class="text-caption text-grey">Apr 2018 — Apr 2019</p>
                <ul class="mt-2">
                  <li>• Resolved technical bugs and managed Incident and Service Requests to ensure system work stability. developed software projects using C#, C++, Java, and Python to meet depend on requirements.</li>
                </ul>
              </div>
            </v-timeline-item>
          </v-timeline>
        </v-card-text>
      </v-card>

      <!-- Education Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-school-outline</v-icon>
          Education
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="6">
              <v-card variant="outlined" class="mb-4">
                <v-card-text>
                  <h3 class="text-h6 font-weight-bold">Bachelor's Degree in Information Technology (IT)</h3>
                  <p class="text-subtitle-1 text-primary">King Mongkut's Institute of Technology Ladkrabang,</p>
                  <p class="text-caption text-grey">2013 — 2017</p>
                  <p class="text-body-2">Relevant Courses: Data Structures, Algorithms, Web Development, Database Systems</p>
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>

      <!-- Language Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-translate</v-icon>
          Language
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="6">
              <div class="mb-4">
                <div class="d-flex justify-space-between mb-2">
                  <span class="font-weight-bold">Thai</span>
                  <span class="text-caption">Native</span>
                </div>
                <v-progress-linear value="100" color="success" height="8"></v-progress-linear>
              </div>
            </v-col>
            <v-col cols="12" md="6">
              <div class="mb-4">
                <div class="d-flex justify-space-between mb-2">
                  <span class="font-weight-bold">English</span>
                  <span class="text-caption">Communicative</span>
                </div>
                <v-progress-linear value="30" color="warning" height="8"></v-progress-linear>
              </div>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>

      <!-- Tech Stack Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-code-braces</v-icon>
          Tech Stack
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3">Frontend</h4>
              <v-chip-group>
                <v-chip color="primary" class="ma-1">Vue</v-chip>
                <v-chip color="primary" class="ma-1">React</v-chip>
                <v-chip color="primary" class="ma-1">TypeScript</v-chip>
                <v-chip color="primary" class="ma-1">Angular</v-chip>
                <v-chip color="primary" class="ma-1">Vuetify</v-chip>
                <v-chip color="primary" class="ma-1">Tailwind CSS</v-chip>
              </v-chip-group>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3">Backend</h4>
              <v-chip-group>
                <v-chip color="success" class="ma-1">Node.js</v-chip>
                <v-chip color="success" class="ma-1">C#.net</v-chip>
                <v-chip color="success" class="ma-1">Express.js</v-chip>
                <v-chip color="success" class="ma-1">Python</v-chip>
                <v-chip color="success" class="ma-1">Perl</v-chip>
              </v-chip-group>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3 mt-4">Database</h4>
              <v-chip-group>
                <v-chip color="warning" class="ma-1">MySQL</v-chip>
                <v-chip color="warning" class="ma-1">PostgreSQL</v-chip>
                <v-chip color="warning" class="ma-1">Oracle</v-chip>
                <v-chip color="warning" class="ma-1">Firebase</v-chip>
                <v-chip color="warning" class="ma-1">Redis</v-chip>
              </v-chip-group>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3 mt-4">Tools & Others</h4>
              <v-chip-group>
                <v-chip color="info" class="ma-1">Git</v-chip>
                <v-chip color="info" class="ma-1">Docker</v-chip>
                <v-chip color="info" class="ma-1">CI/CD</v-chip>
                <v-chip color="info" class="ma-1">Jest</v-chip>
              </v-chip-group>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>

      <!-- Soft Skills Section -->
      <v-card class="mb-6" elevation="2">
        <v-card-title class="text-h5">
          <v-icon class="mr-2" color="primary">mdi-human</v-icon>
          Soft Skills
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3">Communication</h4>
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="success">mdi-check-circle</v-icon>
                    Excellent verbal and written communication
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="success">mdi-check-circle</v-icon>
                    Presentation and public speaking
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="success">mdi-check-circle</v-icon>
                    Technical documentation writing
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3">Leadership</h4>
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="primary">mdi-check-circle</v-icon>
                    Team leadership and mentoring
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="primary">mdi-check-circle</v-icon>
                    Project management
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="primary">mdi-check-circle</v-icon>
                    Agile/Scrum methodologies
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3 mt-4">Problem Solving</h4>
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="warning">mdi-check-circle</v-icon>
                    Analytical thinking
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="warning">mdi-check-circle</v-icon>
                    Creative problem solving
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="warning">mdi-check-circle</v-icon>
                    Debugging and troubleshooting
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-col>
            <v-col cols="12" md="6">
              <h4 class="text-subtitle-1 font-weight-bold mb-3 mt-4">Interpersonal</h4>
              <v-list density="compact">
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="info">mdi-check-circle</v-icon>
                    Team collaboration
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="info">mdi-check-circle</v-icon>
                    Client relationship management
                  </v-list-item-title>
                </v-list-item>
                <v-list-item>
                  <v-list-item-title class="d-flex align-center">
                    <v-icon class="mr-2" color="info">mdi-check-circle</v-icon>
                    Adaptability and flexibility
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-container>
  </div>
</template>
