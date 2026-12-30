Study-Progress Tracker: Breakdown into Small Actions

	1. Add learner

		* Inputs: learner's name (text), weekly study target in minutes (number)
		* Output: a new learner record stored in the tracker

	2. Record session

		* Inputs: learner's name, date of the session, minutes studied
		* Output: a new session entry linked to that learner

	3. Calculate total

		* Inputs: the list of minutes recorded for one learner
		* Output: total minutes studied

	4. Compare against target

		* Inputs: total minutes studied, the learner's weekly target
		* Output: minutes remaining (or "target reached") and a percentage complete

	5. Display report

		* Inputs: learner's name, total minutes, target, comparison result
		* Output: a readable summary, e.g. "Amina: 180 / 300 minutes (60%)"
